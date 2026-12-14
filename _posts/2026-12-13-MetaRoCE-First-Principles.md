---
layout: post
title: Notes on MetaRoCE from First Principles
---

> "Delays in feedback loops are critical determinants of system behavior. They are common causes of oscillations." -
> Donella Meadows

In this post I want to work through MetaRoCE from first principles. MetaRoCE is the RDMA transport that Meta has
specified for its AI fabrics. The post is for network engineers who want to see how such a transport behaves on the
fabrics they design.

The post covers three things:

- **First principles.** The first half asks why a queue forms, how much data fills a link, and how a sender reacts to a
  queue. Then it asks what an incast changes, and what several routes change.
- **MetaRoCE's design.** The second half starts at "An Overview of MetaRoCE". It covers the window and the flows, the
  receiver's part in an incast, what each packet carries, and how a lost packet is resent.
- **Other transports.** Each problem comes with the answers of other transports. Those are TCP Cubic, DCQCN, Swift and
  NSCC in the first half, and Google's Falcon and the Open Compute Project's MRC in the second.

Every congestion control protocol ever built is, underneath, a way of sensing a queue somewhere and reacting to it. The
protocols differ in how they learn of the queue, and in what they do next. Here are five of them:

- **Cubic** waits for a lost packet. A loss most often means that a queue filled the switch's buffer, and the switch
  dropped the packet. Cubic then cuts its window by 30%. The window is the limit on how much data a sender has in the
  network at one time.
- **DCQCN** watches for ECN marks. ECN stands for Explicit Congestion Notification. A switch marks packets once its
  queue passes a set length, well before the buffer is full. The receiver sends the sender a notification, and the
  sender lowers its rate.
- **Swift** measures delay. It timestamps each packet and measures the round trip, the time until the acknowledgment
  comes back. Packets wait in a queue, so a longer round trip means a longer queue. When the round trip passes a target,
  Swift cuts its window.
- **NSCC** uses the ECN mark and the delay together. NSCC stands for Network Signal Congestion Control, and it is the
  congestion control of Ultra Ethernet. It cuts its window for a marked packet whose delay is also over a target. A
  marked packet with a short delay means a queue that is not yet deep. NSCC then keeps its window and sends the next
  packets on other routes.
- **MetaRoCE** uses the first two signals, the loss and the ECN mark. It cuts its window for each packet that is lost or
  marked.

What is a congestion controller for? It's pulled four ways at once. It has to keep the links busy, keep the queues
short, give the senders similar shares, and throw no work away. Work is thrown away when a packet is dropped and resent,
or when a link is paused because a buffer filled. Past a point, improving any one of the four makes another worse.

{: .center}
![Pulled four ways](/images/post36/fig48.png "Past a point, improving one of these makes a neighbor worse")

AI fabrics make all four harder, for three reasons:

- **The switch buffers are shallow.** A shallow buffer absorbs only a short burst. A longer burst fills it, and the
  switch then drops packets or pauses the links that feed it.
- **The hosts send at the same moment.** The hosts of a training job compute for a while, and then they all send. So
  their bursts overlap at the switches, and the links sit idle between bursts.
- **The job waits for its slowest transfer.** A step of the job ends only when its last block of data has arrived, and
  every host waits for that block. So one lost packet, one long queue or one small share delays the whole job, not one
  transfer.

An incast is the case where many hosts send to one host at the same moment. Each sender's first burst is in the network
before any signal can come back, so the reaction comes too late for that burst. Afterward, each sender needs several
round trips to come down to its share. That's why most transports add a separate mechanism for an incast. MetaRoCE's
receiver divides the rate of its port among the senders, and states a rate to each one.

The running example for the whole post is a small one. Eight hosts, h1 to h8, on 100 Gbps links, with 4 KiB packets and
a 10 µs round trip when the network is empty. They run one training job. A host computes for a while and then sends a 1
MiB block to another host. Often several of them send to the same host at the same moment.

If the queue is the thing everyone is sensing, we'd better understand the thing itself first. Why does it form, and what
sets its size? How long does it last, and what does it cost?

## Network Queues

### One burst at one port

h1 is sending a large block to h8. On its own it keeps the link into h8 exactly full: 100 Gbps in, 100 Gbps out, and
nothing waits anywhere. Now h2 also starts sending to h8, at 50 Gbps, and keeps it up for 20 µs.

During those 20 µs the switch port in front of h8's link receives 150 Gbps. The link can carry 100. The extra 50 Gbps
can't leave as fast as it arrives, so it forms a queue in the port's buffer. How big does the queue get? Let's count
what came in and what went out.

{: .center}
![One burst at one port](/images/post36/fig1.png "Where the queue comes from")

In 20 µs, 150 Gbps × 20 µs = 3 Mbit arrives. In the same 20 µs the link sends 100 Gbps × 20 µs = 2 Mbit. The difference,
1 Mbit, is still in the buffer when the burst ends. 1 Mbit is 125 kB, about 30 of our 4 KiB packets.

$$
\hspace{3cm} \text{queue added} = (\text{arrival rate} - \text{link rate}) \times \text{time}
$$

### A queue is a delay

What does the queue mean for one packet? Take the last packet of the burst. When it arrives, 125 kB is already waiting
ahead of it, and the link has to send all of that first. At 100 Gbps, 1 Mbit takes 10 µs. So this packet waits 10 µs,
which in our example is as long as a whole round trip on an empty network.

A queue is a delay for every packet that arrives. The packet waits until the data ahead of it has left:

$$
\hspace{3cm} \text{wait} = \frac{\text{data waiting ahead of the packet}}{\text{link rate}}
$$

For the last packet of the burst, that's 1 Mbit ÷ 100 Gbps = 10 µs.

The formula also works in the other direction, from a wait to a queue. That matters because a sender can't see into a
switch's buffer. A sender can measure time. Suppose a round trip takes 10 µs longer than it does on an empty network.
Then 10 µs × 100 Gbps = 1 Mbit is waiting at some port on the route.

Swift senses a queue this way. It never sees the buffer. It sees the round trip get longer, and works out the queue from
that.

### How the queue clears

The queue doesn't vanish when the burst ends. The 1 Mbit is still in the buffer. The link clears it only while less
arrives than the link can send.

To see why, look at the port as one queue. The link takes packets from the front and sends them at 100 Gbps, its full
speed. New packets join the back at whatever rate the senders send. Suppose h1 goes on at 100 Gbps after the burst. Then
every packet that leaves the front is replaced at the back, and the queue stays at 1 Mbit.

Now suppose the senders slow down, so that only 50 Gbps keeps arriving. Each microsecond, more leaves the front than
joins the back. The queue shortens by the difference, 100 − 50 = 50 Gbps. The queue is 1 Mbit, so it's gone after 1 Mbit
÷ 50 Gbps = 20 µs. Until then every new packet waits behind what's still ahead of it.

{: .center}
![How the queue clears](/images/post36/fig2.png "The queue shortens by what leaves the front and is not replaced at the back")

$$
\hspace{3cm} \text{time to empty} = \frac{\text{queue}}{\text{link rate} - \text{continuing arrival rate}}
$$

Two things set the time to empty. One is the size of the queue: a queue twice as large takes twice as long. The other is
the gap between the link rate and what keeps arriving. The figure takes the same 125 kB queue and makes the gap smaller
in each row. At 95 Gbps the gap is 5 Gbps, and the queue takes 200 µs to clear. With no gap, the queue never clears.

One burst is enough to make a queue. To clear it, the senders have to send less than the link rate. The closer they stay
to the link rate, the longer the queue lasts.

The same counting gives the queue at any moment, not only after a burst. Cut time into short ticks. The queue at the
next tick is the queue now, plus what arrives in the tick, minus what the link can send. It's never below zero:

$$
\hspace{3cm} q[k+1] = \max\big(0,\; q[k] + a[k] - c\big)
$$

A tick is one *packet time*, the 0.33 µs it takes to put a 4 KiB packet on a 100 Gbps link. $q[k]$ is the queue at the
start of tick $k$. $a[k]$ is what arrives during the tick. $c$ is what the link can send in a tick: one packet. Arrivals
above $c$ add to the queue, and arrivals below $c$ let it shrink.

The $\max$ stops the queue at zero, because the link can't send data that hasn't arrived. When less arrives than the
link can send and nothing is waiting, the link has idle time. The capacity of that idle time is gone for good. A link
can't save an idle microsecond and spend it later. And every tick in which more arrives than the link can send adds to
the queue. Every congestion controller is trying to keep the link busy without a queue.

### A bigger buffer trades loss for delay

What if the burst never ends? Then the queue grows for as long as the extra traffic keeps coming. In practice it can't
grow forever. The queue lives in the switch's buffer, and the buffer has a fixed size. Once the buffer is full there's
no room for the extra 50 Gbps, so the switch drops it. Packets are lost at exactly the rate of the excess.

{: .center}
![A full buffer](/images/post36/fig3.png "A buffer trades loss for delay")

A larger buffer absorbs a longer burst before it drops anything. But that room isn't free. A packet that takes the last
free space in a 250 kB buffer has almost 250 kB to wait for. At 100 Gbps that's 20 µs, two whole round trips in our
example. While the buffer stays full, every packet that gets in waits that long, and the rest are dropped.

So a buffer trades loss for delay. If the overload goes on, a bigger buffer doesn't prevent the losses. It only
postpones them, and every packet waits longer in the meantime.

### The same average, a different queue

Go back to the burst: 150 Gbps for 20 µs, then nothing for 20 µs. Its average over those 40 µs is 75 Gbps, comfortably
below the link. Now compare it with a steady 75 Gbps input. Same bytes, same time, same average.

{: .center}
![Same average, different queue](/images/post36/fig4.png "A queue is made by the timing of arrivals, not by their average")

The steady input never goes above the link's rate, so it makes no queue at all. The burst does. For 20 µs the extra 50
Gbps queues up. When the burst stops the queue holds 1 Mbit, which is 125 kB, and the last packet of the burst waits 10
µs. Then nothing arrives, so the link drains the queue at its full 100 Gbps and is done 10 µs later. For the last 10 µs
the link sits idle.

A queue is made by the timing of arrivals, not by their average. Averages are what we measure and plot, and they're
exactly the thing that can't tell you whether a queue formed.

Two inputs with the same average can differ in two ways. One is burstiness: how much of the data arrives in clumps
rather than evenly. The other is synchronization: whether several senders clump at the same moments.

### Four ways to sense a queue

So where can a sender learn about a queue it can't see? There are only a handful of places, and every protocol I know
picks from the same short list.

{: .center}
![Four ways to sense a queue](/images/post36/fig7.png "Every congestion controller senses the queue somewhere on this picture")

1. **A drop.** A packet was lost, most often because the buffer filled. This is the oldest signal. From a full buffer
   it's also the one that comes latest: by then the queue has reached its maximum, and so has the delay. Some switches
   also drop a few packets earlier, on purpose, as a signal. TCP Cubic is built on the drop.
2. **Marks past a line.** Once the queue passes a low line the switch starts to mark a few of the arriving packets, more
   as the queue grows. Past a high line it marks every one. The mark is a pair of bits in the IP header, the ECN bits.
   All of this happens well before the buffer is full. The receiver sees the marks and tells the sender.
3. **The time to cross it.** A queue of a given length adds a known delay. So a sender that timestamps its packets can
   measure the queue without the switch saying anything. Swift does this.
4. **What the receiver sees.** The receiver is the one place where all the senders to one port meet. It can count them,
   and it can see how many marked packets arrived. This one doesn't measure the queue. It tells the receiver who is
   sending, and its main use is the incast.

The first three arrive at different moments in the life of a queue. A delay rises as it grows, a mark comes when it
passes a line, and a drop usually comes when it's full. A later signal means a bigger queue by the time anyone reacts,
and a bigger queue takes longer to clear. A receiver's count doesn't depend on a queue at all. The receiver has it as
soon as each sender's first packets arrive, which is still after the first burst has left.

Only the senders can do anything about a queue. The one thing a sender controls is how much data it keeps in the network
before hearing back. If it keeps too little there, the link sits idle. If it keeps too much, a queue forms. So how much
is the right amount?

## Keeping the Link Busy

### Waiting after every packet

h1 has a 1 MiB block to send, which is 256 packets of 4 KiB. Start with the simplest sender. It sends one packet, and it
waits for the acknowledgment before it sends the next.

Follow one packet. h1 takes one packet time, 0.33 µs, to put it on the wire. The packet then crosses the fabric, h8
acknowledges it, and the acknowledgment comes back. All of that takes 10 µs, from the moment the packet starts to leave
until its acknowledgment is back. That time is the round trip.

For the rest of the round trip the link into h8 carries nothing. So the link is busy for 0.33 µs out of every 10 µs,
about 3% of the time. At one packet per round trip, the block takes 256 × 10 µs = 2.56 ms.

{: .center}
![One packet in flight, eight, or enough](/images/post36/fig8.png "The link is busy only while a packet is on the wire. Keeping more in flight fills the gaps")

To use the idle time, h1 sends the next packets before the first is acknowledged. Packets that are sent and not yet
acknowledged are *in flight*. With 8 in flight the link is busy for 8 × 0.33 = 2.6 µs of every 10 µs, about a quarter of
the time. Each extra packet in flight adds another 0.33 µs of busy time per round trip. That goes on until the link has
no idle time left:

$$
\hspace{2cm} \text{rate with } k \text{ packets in flight} = \frac{k \times \text{size}}{\text{round trip}} \quad \text{until the link is full}
$$

Here $k$ is how many packets h1 has in flight. $\text{size}$ is the bytes in one packet. $\text{round trip}$ is the 10
µs from a packet starting to leave until its acknowledgment is back. With one packet in flight the rate is 4096 × 8 bits
every 10 µs, about 3.3 Gbps. With 8 in flight it's about 26 Gbps.

The link is full when the packet times of the packets in flight add up to one round trip. That's 10 µs ÷ 0.33 µs, about
30 packets. The number doesn't depend on this fabric or on any protocol. It's the time the feedback takes, divided by
the time it takes to send one packet.

### How much fills the link: the pipe

About 30 packets in flight fill the link, and that amount has a name. The link's rate gives the same count. A round trip
takes 10 µs. In that time the link can send 100 Gbps × 10 µs = 1 Mbit, which is 125 kB, about 30 packets. That amount is
the pipe, also called the bandwidth-delay product. It's the data the route holds while acknowledgments are on their way
back.

{: .center}
![The pipe](/images/post36/fig10.png "What the route holds while acknowledgments come back")

Now look at those 30 packets from h1's side. Each packet in flight is acknowledged 10 µs after it left, and h1 then
sends a new one in its place. So h1 sends 30 packets every 10 µs. That's 3 packets per microsecond, or 98 Gbps. It's a
little under 100 Gbps only because 30 is a rounded number. The general form is Little's law:

$$
\hspace{3cm} L = \lambda \times T
$$

$L$ is the number inside, 30 packets in flight. $T$ is the time each one spends inside, the 10 µs round trip. $\lambda$
is the rate at which they come and go, 3 per microsecond.

The law matters because of what a sender controls. A sender controls $L$, the number of packets it keeps in flight. What
it wants is a rate, and the law gives it: the rate is $L$ divided by the round trip. The sender doesn't control the
round trip. A queue makes the round trip longer, and then the same number in flight gives a lower rate.

The limit a sender puts on its packets in flight is its **window**. Suppose the sender always has data to send, so the
window is what holds it back. Then the number in flight is the window, and the law reads:

$$
\hspace{3cm} \text{throughput} \approx \frac{\text{window}}{\text{round trip}}
$$

With a window of 30 and a round trip of 10 µs, that's the 98 Gbps from above. I'll use this one line three times below.
The first use is windows that add up to more than the pipe. The second is an application that gives the sender less than
its window. The third is two senders with the same window on different round trips.

### More than the pipe only adds delay

Start below the pipe. Take h1 alone with a window of 15, and plenty of data to send. With 15 packets in flight the link
is busy for half of each round trip. So throughput is 15 packets every 10 µs, which is half the link.

Now go above the pipe. For h1 alone, a window above 30 changes nothing. h1's own link is no faster than h8's port, so h1
can't put more than 30 packets into a round trip. The rest of its window goes unused.

A queue forms at the port only when a second sender joins. Say h2 sends to h8 as well. Now packets reach the port on two
links and leave on one, so count the two windows together. Up to 30, the packets all fit in the pipe. Above 30, the port
can't send any faster, and the extra packets wait in its queue. Every queued packet adds one packet time, 0.33 µs, to
the round trip.

{: .center}
![The knee](/images/post36/fig11.png "Throughput stops rising at the pipe. Delay starts rising there")

Take 25 packets from h1 and 20 from h2, 45 in all. The pipe holds 30 of them, and the other 15 stand in the queue. Those
15 add 15 × 0.33 = 5 µs, so the round trip grows from 10 µs to 15 µs.

Throughput is now 45 packets every 15 µs. That's 3 packets per microsecond, the same as 30 packets every 10 µs. The link
is still 100% busy, so a throughput graph shows nothing wrong. The 15 extra packets added no throughput, only 5 µs of
delay.

Up to the pipe, a bigger window gives more throughput. Beyond it, throughput is capped and only the delay grows. The
change comes when the windows at a port add up to the pipe, and that point is called the knee. Almost every congestion
controller is trying to hold that point: enough in flight to fill the link, and little enough to leave the queue empty.

### Posted, window, in flight, queued

Four numbers describe the data a sender is handling, and they're easy to mix up:

- *Posted* is what the application has handed to the sender and has not yet seen complete.
- The *window* is the most that the sender allows itself to have in flight. It's the number that congestion control
  changes.
- *In flight* is what the sender has sent and not yet seen acknowledged, wherever those packets are.
- *Queued* is what is waiting in the buffer at the port.

Two rules connect them. Whichever of posted and window is smaller sets what is in flight. And the queue is what is in
flight toward the port, minus the pipe.

{: .center}
![Posted, window, in flight, queued](/images/post36/fig12.png "Whichever of posted and window is smaller sets what is in flight")

In case A the application has posted 20 packets and the window allows 60. Posted is the smaller number, so 20 are in
flight and the window isn't the limit. All 20 fit in the pipe of 30. Nothing is queued, and the link runs at 67%.

In case B the application has posted 256 packets and the window is 25. Now the window is the smaller number, so 25 are
in flight. h2 has 20 more in flight to the same port, which makes 45 toward h8's port. Of those, 30 fill the pipe and 15
stand in the queue. Those 15 add 5 µs to the round trip.

The queue rule holds while the sending is steady, and the queue is never less than zero. A burst is different. Two
senders can each be under their share, and their packets can still reach the port in the same instant. Those packets
queue for a moment.

### Equal windows are not equal rates

Throughput is the window divided by the round trip. So equal windows give equal rates only for equal round trips.

Take two senders, A and B, each with a window of 15 packets. A's round trip is 10 µs. B's route crosses a port where
other traffic keeps a queue of about 30 packets. At 100 Gbps that queue is a 10 µs wait for each of B's packets, so B's
round trip is 20 µs.

{: .center}
![Equal windows, different rates](/images/post36/fig13.png "The same fifteen packets, spread over a round trip twice as long")

A sends 15 packets every 10 µs, about 49 Gbps. B sends 15 packets every 20 µs, about 25 Gbps. B gets half of A's rate
from the same window.

A window is a count. A rate is that count divided by the round trip, and the sender doesn't control the round trip.

Two things follow, and both come back later. The first is unequal shares. Of the senders that share a link, the one with
the shorter round trip gets more from the same window. The second is a use for the effect. A transport with several
routes carries less on a slower route, with the same share of its window.

### A window or a rate

A sender needs a rule for when the next packet can leave. There are two such rules.

A **window** is a limit on packets in flight. Before each packet the sender asks: am I within my limit on packets in
flight? An acknowledgment frees a slot, and the next packet leaves right away.

A **rate** is a limit on how often packets leave. The sender runs a timer, called a pacer, and asks before each packet:
is it time for the next one to leave? An acknowledgment doesn't move that time.

{: .center}
![A window or a rate](/images/post36/fig14.png "Before each packet, one question or the other")

Take a sender with a round trip of 10 µs that sends eight packets per round trip. With a window of 8, it sends the eight
packets back to back in 2.6 µs, and then it waits for acknowledgments. With a pacer at the same average rate, it sends
one packet every 1.25 µs, spread over the whole 10 µs.

The throughput is the same, 8 packets per 10 µs. The port sees a burst of eight in one case and a steady trickle in the
other. That matters at a shared port. Bursts from two senders can arrive together, and then they make a queue.

Now keep both settings fixed and change the network in two ways. The table shows what each sender does, with no feedback
at all.

| | window of 8 | one packet every 1.25 µs |
|---|---|---|
| the round trip doubles to 20 µs | 8 packets per 20 µs. Throughput halves, and nothing was adjusted. | the same rate as before. 16 packets are now in flight. |
| acknowledgments stop | sends its eighth packet and waits. | keeps sending at the same rate until something changes it. |

The sender with the window slows down by itself. Each acknowledgment frees one slot, and a slot now takes 20 µs to come
back. It also stops when the acknowledgments stop. The paced sender does neither.

A sender can use both limits, and then it gets both effects. The window stops it when acknowledgments stop, and the
pacer spreads its packets out. A packet leaves only when both answers are yes: the window has room, and the packet is
due.

Either limit can be adjusted by congestion feedback, using any of the four ways to sense a queue. TCP Cubic cuts its
window when a packet is lost. DCQCN lowers its rate when marked packets are reported back to it. Swift lowers its window
when the round trip grows.

The right window is the pipe divided among the senders that share it. A sender knows neither the size of the pipe nor
how many others share it, and both change. So the network has to tell the sender, and a round trip passes between the
signal and its effect.

## Reacting to the Queue

### Two senders, one port

h3 starts sending to h8 while h1 is still going. Each keeps a window of 20 packets. Alone, either would fit inside the
pipe of 30 with room to spare. Together they put 40 packets into a route that holds 30, so 10 packets stand in the queue
at h8's port. Ten packets at 0.33 µs each add about 3 µs, and the round trip stretches from 10 µs to about 13.

{: .center}
![Two senders, one port](/images/post36/fig15.png "Forty in flight, room for thirty")

Neither sender can see the queue they share, and neither can calculate its share. All a sender can do is change its
window and see how its signals respond.

### A round trip from the signal to its effect

In the scenario above, 40 packets are in flight, the pipe holds 30, and 10 packets are queued at h8's port. Say the port
marks any packet that finds 4 or more ahead of it. A sender learns about the queue only through that mark, and the mark
takes time to get back.

Why doesn't the switch tell h1 itself? A mark costs the switch almost nothing, because the packet is already passing
through. A message back to h1 is a new packet to build, one for every sender, exactly when the port is busiest. Some
newer designs do send it, so that h1 hears sooner, and Google's
[Bolt](https://www.usenix.org/conference/nsdi23/presentation/arslan) is one. MetaRoCE takes its marks from the receiver,
so this section follows the mark through h8.

The marked packet goes on to h8, which copies the mark into its acknowledgment. h8's port is the last one before h8. So
the acknowledgment reaches h1 about half a round trip after the mark was set, 5 µs here. Only then does h1 know there's
a queue, and everything it sent in those 5 µs is already on its way. h1 cuts its window.

A cut doesn't touch any packet already sent. It only means fewer new ones leave from now on. The packets already sent
keep arriving at the port for another half round trip. That means the port feels the cut a full round trip, 10 µs, after
the mark was set.

And that's the best case. A packet marked at the back of the 10-packet queue first waits about 3 µs for its turn. So its
mark reaches h1 after 8 µs. The deeper the queue, the later h1 hears of it.

{: .center}
![One round trip from the mark to its effect](/images/post36/fig16.png "The mark is set, h1 learns of it half a round trip later, and the port feels the cut after a full one")

That round trip of delay causes two problems. The first is that whatever h1 sends during it is still coming. If each
window stayed at 20, the queue would stay at 10 packets for the round trip. But every sender grows its window while no
marks arrive. A growing sender keeps adding packets through the whole round trip, and the queue grows with them.

That extra growth is the **overshoot**. Its size depends on how fast the senders are adding packets, and on how long the
round trip gives them to do it.

The second problem is that the cut is late too. It answers a queue from a round trip ago, and that queue can be empty by
now. Then the window drops below what the link needs. No marks arrive while the queue is empty, so the window grows past
the right value again, and the next marks are late again. Those swings are **oscillation**.

A sender that grows and cuts in small steps makes small swings. A sender that takes large steps makes large swings,
because each step lands a round trip after the queue it answers. Sometimes it never settles. The size of each step is
what the rule has to get right.

### How much to grow, how much to cut

A sender acts on two events, and the signal in this example is the ECN mark. The first event is a mark. A marked packet
means that the sender's packets met a queue, so the window must shrink. The second event is a round trip with no mark.
Then the packets most likely met no queue past the marking line, so the window can grow. It's only likely, because
between its two lines a switch marks some packets and not others.

The same two events exist for the other signals, a loss and a delay over a target. Whatever the signal, a rule has to
say how much to grow and how much to cut. Each amount can be too large or too small, so start with what goes wrong in
each case.

**A cut can be too deep or too shallow.** Take two senders at one port. The pipe holds 30 packets, so the link is full
when the two windows add up to 30. That point is the knee.

Suppose each window has grown to 24, and each sender has enough data to keep its window full. That's 48 packets in
flight. The pipe holds 30 of them, and the other 18 wait in the queue. Marks come back, and both senders cut. Compare
two sizes of cut.

Suppose both senders halve their windows, to 12 each. The total is 24, which is below the pipe. The queue drains, and
after that the link is only 24 ÷ 30 = 80% used. That cut is too deep.

Suppose both cut by 20% instead, to about 19 each. The total is about 38, so the link stays full. But 38 − 30 = 8
packets are still in the queue. They stay there for as long as the windows stay at 19. That cut is too shallow.

{: .center}
![How deep to cut](/images/post36/fig18.png "Halving leaves the link idle. A 20% cut leaves a queue")

So the right size for a cut depends on how far the total is above the pipe. Here the right cut is 18 packets out of 48,
a little over a third. Had the total been 33, the right cut would be 3 packets. A sender knows neither the total nor the
pipe, so it can't work that out.

**Growth can be too slow or too fast.** Go on from the two halved windows. The total is 24, so the link is 6 packets
short of full. Suppose the two windows together grow by one packet per round trip. Then the link takes six round trips
to fill. If they grow by six packets per round trip, it takes one.

Fast growth looks better, but the senders don't stop at 30. They don't know that the link is full until a mark comes
back. And the effect of a cut reaches the port about a round trip after the port set the mark. In that round trip the
fast senders add six more packets, and all six wait in the queue. The slow senders add one.

That's the overshoot again. Slow growth leaves the link idle for longer, and fast growth builds a bigger queue.

**The baseline rule.** The classical rule is TCP's, and it has two parts. In each round trip with no signal, the sender
adds a fixed amount to its window. On a signal, the sender removes a fixed fraction of its window. The rule is called
additive increase, multiplicative decrease.

Take classical TCP's numbers, one packet and a half. A window of 20 becomes 21 after one round trip with no signal, and
22 after the next. A signal then halves it to 11.

$$
\hspace{1cm} \text{a round trip with no signal: } W \leftarrow W + a \qquad\qquad \text{a signal: } W \leftarrow (1 - d) \times W
$$

$W$ is the window in packets. $a$ is the amount added per round trip, one packet in classical TCP. $d$ is the fraction
removed on a signal, a half in classical TCP. Classical TCP's signal is a lost packet.

How does a sender add $a$ once per round trip? It doesn't time the round trips. It counts the packets that are
acknowledged.

Take a window of 20. About 20 packets are acknowledged in one round trip. So the sender adds a ÷ 20 for each packet
acknowledged, and 20 of those additions make $a$. In general, each packet acknowledged with no signal adds a ÷ W. As the
window grows, each packet adds less, but more packets are acknowledged per round trip. So the total stays at $a$ per
round trip.

The rule counts packets, not acknowledgments. An acknowledgment that covers four packets adds 4 × a ÷ W. So the growth
is nearly the same however the receiver groups its acknowledgments.

Every rule in this post is this rule with one part changed. The choices come next: three ways to grow, and two settings
for a cut.

**Three ways to grow.** Say two senders share the pipe, and one of them stops. The other has a window of 10, so it's now
20 packets short of the pipe. There are three ways to grow those 20 packets.

{: .center}
![Three ways to grow](/images/post36/fig49.png "A fixed amount, doubling, or by how much room there seems to be")

**A fixed amount per round trip** is what the baseline rule does. Its advantage is a small overshoot. A signal takes a
round trip to arrive, and in that round trip the sender adds only $a$. A fixed amount also brings unequal senders toward
equal shares, as the next subsection shows.

Its drawback is that it's slow when the window has far to go. At one packet per round trip, 20 packets take 20 round
trips. A 1 MiB block is 256 packets, and the sender has sent all of them before then. Classical TCP grows this way. So
do Swift, MetaRoCE and DCTCP, the data-center variant of TCP.

**Doubling** adds one packet for each packet acknowledged. A window of 10 has 10 packets acknowledged in a round trip,
so it becomes 20, and then 40. TCP calls this slow start, because a new connection begins it from a small window. From
any window, doubling reaches the pipe within a few round trips.

Its drawback is the last step. Each doubling adds as many packets as the window already held. So the last doubling can
pass the pipe by up to that many. Here the window goes from 20 to 40, which is 10 past the pipe.

A sender that is alone can't use those 10 packets, because its own link is no faster than the port. But its window still
allows 40. When a second sender starts and a queue forms, the first sender can have 40 packets in flight.

So a sender doubles only from a small window: at the start, and again after a timeout. It stops doubling at the first
signal, or at a threshold that it kept from its last cut.

**By how much room there seems to be.** The sender grows fast while it has reason to think it's far below the limit, and
slowly when it's near. There are two ways to judge the room.

Cubic and DCQCN use memory. Each remembers the window or rate that it had at its last cut, and takes that value as its
estimate of the limit. It climbs back toward that value quickly, slows down as it gets close, and then tries going past
it. DCQCN closes half the gap at each of five steps, which is the curve drawn here.

NSCC judges the room from the delay. The further the delay is under its target, the faster its window grows.

**Two settings for a cut.** A rule has to set how deep each cut is, and how often the sender can cut.

*How deep.* The baseline rule removes a fixed fraction. One signal tells the sender that there's a queue, but not how
big the queue is. So the window gets the same cut whether it's a little too large or far too large. To do better, the
sender has to learn how big the queue is. There are two ways.

The first way is to count marks. When more packets are in flight than the pipe holds, the extra packets wait in the
queue. More extra packets make a longer queue, and more of the arriving packets find it past the marking line. So the
number of marked packets rises with the excess. The sender makes a small cut for a few marks, and a large cut for a
round trip full of them. For that, the receiver has to report how many packets were marked, not only that some were.

The second way is to measure the delay. "Reacting to a delay instead of a mark", below, shows how.

*How often.* A cut doesn't stop the marks at once. The packets already in flight were sent before the cut, and for about
a round trip they keep coming back marked. A sender that removed a fixed fraction for each of those marks would cut
again and again for one queue.

Rules avoid that in two ways. Most rules cut at most once per round trip. After a cut, the sender ignores further marks
until the packets sent after the cut start coming back. The other way is to make each cut small. The sender removes a
small fixed amount for every marked packet, as its acknowledgment arrives.

Here are both rules, run on the two senders and the port from "Two senders, one port". A real receiver doesn't
acknowledge every packet. So in both runs h8 sends one acknowledgment for every fourth packet of a sender. Each
acknowledgment reports how many of the packets it covers were marked.

{: .center}
![One cut per round trip, or a cut on every mark](/images/post36/fig50.png "One cut and the rest ignored, or a small cut for every mark")

In both runs, 20 of h1's packets come back marked, in five acknowledgments of four packets each.

The first rule halves the window at the first of those acknowledgments, from 20 to 10. It ignores the other 19 marks,
because their packets left before the cut.

The second rule takes half a packet off the window for every mark. Each acknowledgment reports four marks, so it takes 4
× ½ = 2 packets off. Five acknowledgments take 10 packets off, so this window also ends at 10. Its first cut comes as
early as the first rule's.

The two rules agree here for a reason. One whole window of packets was marked, and 20 marks × ½ packet is 10 packets,
half of 20. Suppose only 10 packets had been marked. The second rule would have taken 5 packets off, and the first would
still have halved.

That's the reason to cut on every mark. The sender doesn't choose the size of the cut, because the number of marks sets
it. The cut also stays a fraction of the window. A window twice as large has twice as many packets marked, and it loses
twice as much.

The drawback is that this rule never pauses. Suppose the queue is still over the marking line when the packets sent
after the first cuts reach it. Those packets are marked too, and each of them cuts the window again. But the sender has
already cut for that queue. Marks like these are **stale marks**.

h1 had none in this run, because the queue fell below the line within a round trip. An incast has many, because its
queue takes several round trips to drain.

So a rule makes three choices: how the window grows, what sets the size of a cut, and how often it cuts. The end of this
section lists what each transport chooses.

### How two senders end up with equal shares

A sender doesn't know its fair share, and a second sender can appear at any moment. Even so, two senders that follow the
baseline rule end up with equal shares of a link. Here's why.

{: .center}
![Two senders move toward equal shares](/images/post36/fig19.png "Equal increase and proportional decrease, repeated")

Both windows grow until the marks arrive, which is after their total has passed the pipe, and then both are cut. Growth
adds the same number of packets to each window, so the gap between them stays as it was. A cut takes the same fraction
from each, so the larger window loses more packets, and the gap shrinks. Every round of growing and cutting shrinks the
gap again, until the two windows are equal, whatever they started at.

A cut by a fixed number of packets wouldn't do that. Both windows would lose the same amount, and the gap would stay.

This is the Chiu and Jain result. It rests on three assumptions. The senders see the same signal at the same moment.
Their round trips are equal. And there is one port between them.

In practice the round trips are the first of these to differ. A sender with a shorter round trip gets a higher rate from
the same window, and it also adds its $a$ more often. It ends up with more than an equal share.

### Reacting to a delay instead of a mark

The section on cuts gave two ways for a sender to learn how big the queue is. The first was to count marks. The second
is to measure the delay, and this section shows how.

Take h1 and h3 again, each with a window of 20, and the 10 packets that wait in the queue at h8's port. Each queued
packet adds one packet time, 0.33 µs, so the queue adds 10 × 0.33 = 3.3 µs. Every packet's round trip is now 10 + 3.3 =
13.3 µs.

**What one sample says.** h1 can't see that queue. But a sender that timestamps its packets gets the round trip with
every acknowledgment, and h1 can work backward from it. The round trip is 13.3 − 10 = 3.3 µs longer than on an empty
network. At 0.33 µs for each queued packet, that's 3.3 ÷ 0.33 = 10 packets in the queue.

One sample is enough to work out how deep the queue is. For that, the sender has to know the round trip of the empty
network and the rate of the port. One mark gives one bit: the queue was past the marking line, or it wasn't.

**The target and the cut.** A sender that works from delay needs a round trip that it's willing to accept. That value is
its *target*. Say the target is 11 µs. That's the 10 µs of an empty network plus 1 µs of queue, which is 3 packets.

While the round trip is below the target, the window grows as before. When the round trip is above the target, the
sender cuts its window.

How big is the right cut? The round trip is 13.3 µs, which is 2.3 µs over the target. So 2.3 ÷ 13.3, about 17%, of the
round trip is over the target.

The same 17% of the packets in flight are too many, and here is why. Packets in flight are rate × round trip. The link
is full, so the port goes on sending 3 packets per microsecond. The packets in flight then rise and fall with the round
trip: 40 packets at 13.3 µs, and 33 packets at 11 µs.

So cut both windows by 17%, from 20 to 16.5. Now 33 packets are in flight. At 3 packets per microsecond that's a round
trip of 11 µs, which is the target. The delay gave the size of the cut directly.

Here is that cut as a rule:

$$
\hspace{1cm} \text{round trip above the target: } W \leftarrow W \times \left(1 - b \times \frac{\text{round trip} - \text{target}}{\text{round trip}}\right) \qquad \text{at most once per round trip}
$$

$W$ is the window, and the round trip is the measured one. $b$ is a setting between 0 and 1 that scales the cut. With
$b$ = 1 the cut is the full 17%, as above. A smaller $b$ makes each cut gentler, and the window then comes down to the
target over several cuts.

The rule cuts at most once per round trip, for the reason from earlier. The packets already in flight keep reporting the
old delay for about a round trip. A rule of this kind also caps the cut, so that one very long sample can't remove most
of the window.

The two signals differ in other ways too, and the table sets them side by side.

| | a mark | a delay |
|---|---|---|
| what it says | this packet met a queue past the line | this packet's whole trip took this long |
| how much it says | one bit, so the size comes from counting marks | a number, so one sample gives the depth, once the empty round trip is known |
| when it shows | when the queue passes the marking line | from the first packet queued, though it counts only once it passes the target |
| who has to help | every switch on the way has to mark, at a sensible line | the two NICs have to timestamp well enough to tell a few microseconds apart |
| what it can't say | how deep the queue is, from one mark | which link is slow, or whether the time was lost in a host |

A delay can't say where the time was lost. So a design built on delay has two things to settle. The first is which part
of a round trip belongs to the fabric. The second is what to set the target to. Swift is the best-known controller of
this kind, and the figure shows its answer to each.

{: .center}
![What a delay sample contains, and a target that moves](/images/post36/fig44.png "A round trip holds fabric time and host time. The target rises as the window shrinks")

**Which part of a round trip belongs to the fabric.** A round trip includes time inside the two hosts. A packet can wait
inside h8's NIC while h8 is busy. h1 sees that wait as a longer round trip, but a cut at h1 shortens no queue in the
fabric.

So Swift measures the two parts apart. h8 times how long it held the packet, and writes that time into the
acknowledgment. h1 takes it off the round trip, with the time the acknowledgment waited in h1's own NIC. Those two times
are the host part, and what's left is the fabric part. Swift keeps a window for each part, each with its own target, and
sends under the smaller of the two.

**What to set the target to.** One fixed number doesn't work, for two reasons.

The first reason is the number of senders. Suppose seven senders each send exactly their share. Some of their packets
still reach the port at the same moment by chance, and a short queue forms. The more senders there are, the deeper that
queue gets. Swift's paper finds that it grows with the square root of their number.

With a small fixed target, that queue puts the round trip over the target. Every sender then cuts, though none of them
is sending more than its share.

A sender can't count the other senders, but its own window is a clue. More senders means a smaller window for each,
because they divide the pipe among them. So Swift raises its target as its window shrinks.

The second reason is the length of the route. A packet that crosses three switches takes longer than a packet that
crosses one, with no queue anywhere. With one target for every sender, set for the long route, a sender on the short
route can build a queue before it reacts. And where the two share a port, the long-route sender passes the target first
and keeps cutting.

Swift's answer is to add a fixed amount to the target for each hop on the route. The receiver supplies the hop count.
Every IP packet carries a hop counter, the TTL. The TTL starts at a known value, and each switch that routes the packet
takes one off. The receiver subtracts the TTL that arrived from the starting value, and returns that number of hops in
its acknowledgment.

So Swift's target for the fabric has three parts: a base, an amount for each hop, and an amount that rises as the window
shrinks.

A sender can also use a mark and a delay together. That's useful once there are several routes, and the section on
several routes shows how.

### One rule doesn't fit every situation

The baseline rule makes small moves. It adds one packet per round trip, and it cuts on a signal. Small moves are right
when the window is already close to the sender's share of the pipe. Often the window is far from its share. Follow h1
through one job to see when.

{: .center}
![One job, five situations](/images/post36/fig55.png "Small moves suit the steady state. The start, new room and an incast each need something else")

The solid line is h1's window. It doubles at the start, and after the first signal it follows the baseline rule, with
classical TCP's numbers. The dashed line is h1's share: the pipe of 30 packets, divided by the number of senders at h8's
port. That share is the right window for h1. h1 can't see the dashed line, and it moves twice.

The bars show the gap between the two lines in each round trip. Where the window is below the share, capacity is left
idle. Where the window is above the share, packets are queued.

The job takes h1 through five situations.

**Start.** h1 begins with a window of 1 while h3 is also sending to h8, so h1's share is 15. At one packet per round
trip that takes 14 round trips, so even classical TCP doubles first: 1, 2, 4, 8, 16.

**Steady state.** The first signal ends the doubling, and the baseline rule takes over. h1's window now moves between 8
and 16 around a share of 15, which is the situation the rule was made for.

**Regaining.** Then h3 stops, and h1's share doubles to 30, but nothing tells h1. It keeps adding one packet per round
trip, so it needs 15 round trips to fill the link.

**Far too large.** Then six more senders start, and h1's share falls to about 4. h1's window is near 30, and the rule
can only halve it once per round trip: about 15, 8 and 4. In each of those round trips, h1's extra packets wait in the
queue.

**Idle.** Last, h1's block ends. No packets leave, so no acknowledgments come back, and h1 gets no signal at all. When
the next block comes, h1 can't tell whether its old window is still right.

So a controller doesn't run one rule all the time. It has a **mode** for each of these situations, and a test that moves
it from one mode to the next. The table lists the five modes. For each one it gives what the sender needs, the
approaches, and what they cost.

| the mode | what the sender needs | the approaches | what they cost |
|---|---|---|---|
| start | a first window, before any feedback | double from a small window, or start high and correct | doubling wastes round trips on a short block. Starting high sends a burst that something else has to absorb |
| steady state | to stay near its share | small steps up, and a cut on a mark or a delay | an idle link after a deep cut, or a standing queue after a shallow one |
| regaining | to fill room that has opened, or to recover after a cut | keep the fixed step, climb back fast to the window before the last cut, or grow faster the lower the delay is | speed, against trusting old information: the room can already belong to another sender |
| far too large | to come down fast | keep cutting, reset the window in one step, or take a limit from the receiver | speed, against acting on one measurement: a false alarm collapses a healthy flow |
| idle | to know whether the old window is still right | stop growing while the window isn't used, and after a pause either start over or keep it | starting over is slow. A kept window can leave as one burst that nothing has tested |

The hard part is the change from one mode to the next. Each test works on a signal that's already old when it arrives.
Each test also adds a threshold that someone has to tune. Doubling showed the problem earlier. Its last step can pass
the share by a whole window before the first signal ends it.

So more modes make a controller faster in each situation. They also give it more ways to be in the wrong mode.

### What each transport chooses

Start with the steady state. A rule makes three choices there: how the window grows, what sets the size of a cut, and
how often it cuts. The table gives the three choices of each transport in this post. No two transports make the same
three.

| | how it grows | what sets the size of the cut | how often it cuts |
|---|---|---|---|
| TCP Cubic | fast while it's far below the window it had at its last cut, slowly near it, and faster again beyond it | nothing. The cut is a fixed fraction, 30% as recommended | once per congestion event: a loss, or a mark where ECN is on |
| DCTCP | a fixed amount per round trip | the fraction of its acknowledged bytes that were marked, averaged over several round trips and halved | about once per round trip |
| MetaRoCE | a fixed amount per round trip | the number of marked packets, a fixed amount for each | with every acknowledgment that reports a mark |
| DCQCN | in five steps, each closing half the gap to its rate before the cut. Then in fixed steps, then larger ones. A timer and a byte counter trigger the steps | an estimate of how steadily notifications have arrived | with every notification. The receiver sends at most one per connection every 50 µs |
| Swift | a fixed amount per round trip | how far the round trip is over the target | at most once per round trip |
| NSCC | faster the further the delay is under its target, and faster again while the delay stays near zero | how far the delay is over the target, and only when a mark came with it | at most once per round trip |

Two entries in the table need more explanation. One is how DCTCP and MetaRoCE each size a cut from the marks. The other
is what DCQCN uses in place of a count of marks.

**DCTCP and MetaRoCE both count marks, in different ways.** Both cut more when more packets come back marked. The
difference is how soon the count becomes a cut.

MetaRoCE cuts for each marked packet as its acknowledgment arrives, as the two runs showed. DCTCP cuts at most once per
round trip, by half of a running average. The average is of the fraction of its packets that came back marked, taken
over several round trips.

The average makes DCTCP steady, because one unusual round trip moves it little. It also makes DCTCP slow. With a common
setting, each round trip moves the average one sixteenth of the way toward the new fraction. So after a long time with
no marks, one round trip with every packet marked lifts the average to about 6%. The cut is then about 3%.

| | DCTCP's cut | MetaRoCE's cut |
|---|---|---|
| a quarter of the packets marked, for many round trips | 12.5% of the window | 12.5% of the window |
| every packet of one round trip marked, after a long time with no marks | about 3% of the window | 50% of the window |

So the two agree while the marks are steady, and MetaRoCE is much faster when the marks start suddenly. The cost of that
speed is the stale marks from earlier.

**DCQCN's sender never learns the count.** DCQCN also works from marks. But its receiver sends at most one notification
every 50 µs for each connection, and the notification carries no count. So one marked packet and a thousand look the
same to the sender. A mark can also wait up to 50 µs, until the receiver can send its next notification.

In place of a count, the sender keeps an estimate of how steadily notifications have been arriving. So the size of
DCQCN's cut depends on how long the marks have kept coming, not on how many packets were marked. A new connection's
first cut is a half. The 50 µs is the setting of the paper's deployment, not a constant of the protocol.

**The other modes.** The table above also covers regaining, because each transport regains the way it grows. The next
table covers the start and the far-too-large case, and the transports differ as much there. In the table, a timeout
means that the sender has waited a set time and no acknowledgment has come. The idle mode comes back later, with
MetaRoCE's fast start.

| | start | far too large |
|---|---|---|
| TCP Cubic | doubles from about ten packets, until the first loss or mark, or until it reaches a threshold kept from its last cut. With HyStart++ the doubling can end sooner, before any loss | one cut of about 30% for a loss or a mark. After a timeout, a window of one packet and doubling again |
| DCTCP | as TCP: doubles from a small window | as classical TCP: a half for a loss, and one packet after a timeout |
| MetaRoCE | about one pipe, sent before the first acknowledgment | a rate from the receiver, and the window comes down to it over several round trips |
| DCQCN | none: it begins at the full rate of its link, if its host has no other connection running | nothing of its own: one cut for each notification, while paused links hold the burst |
| Swift | no start mode: its paper says the first window matters little, because its flows are long-lived | a cut sized by the delay, a window that can fall below one packet, and the smallest window after repeated timeouts |
| NSCC | its largest window | a reset in one step, to what got through |

TCP has the most modes. Swift comes closest to one rule for every situation, because the delay sizes its cut in the
far-too-large case too. MetaRoCE's sender has a start mode and one rule after it. It leaves the far-too-large case to
the receiver, which states a rate.

All of these rules need several round trips to work. Two senders find their shares by passing the pipe and cutting,
again and again. When seven senders start at once, their first burst alone is too much. And no rule can take back
packets that are already sent.

## Incast: When Seven Senders Start at Once

### The first round trip is already too late

Seven hosts, h1 to h7, each start sending a 1 MiB block to h8 at the same instant. Each uses its own connection. That's
an incast: many senders start sending to one receiver at the same moment. Each sender uses the window that's right for a
sender alone, which is the pipe of 30 packets.

Let's count the first round trip:

- **Offered.** The seven senders put 7 × 30 packets of 4096 bytes into the network. That's about 860 kB.
- **Served.** h8's port can send 100 Gbps × 10 µs = 1 Mbit in the same time, which is 125 kB.
- **Left waiting.** The difference is 860 − 125 = 735 kB.

That 735 kB has to wait somewhere or be dropped, and the only place to wait is the port's buffer. If the buffer has less
room than 735 kB, the rest is dropped. At 100 Gbps, 735 kB takes about 59 µs to send, which is six round trips.

{: .center}
![Seven senders, one port, one round trip](/images/post36/fig21.png "860 kB offered, 125 kB served")

This count doesn't depend on what the senders do afterward, and the reason is timing. A sender's first packet reaches
the port after half a round trip. A mark set there needs another half round trip to come back. By then the sender has
sent its whole window. So feedback can't take back the first round trip. It can only change what the senders do next.

### Why a sender can't start small

Can the senders avoid the burst by starting with less? There are two ways to try.

**A small fixed window.** Suppose each of the seven starts with a window of 4. Seven windows of 4 are 28 packets, below
the pipe of 30, so no lasting queue forms. The port is busy 28 packet times in every 30. A short queue still forms in
the first packet times, because seven bursts arrive together, but it drains within a round trip.

The drawback appears when a sender is alone. A single sender with a window of 4 uses 4 ÷ 30 = 13% of the link.

**Doubling from a small window.** This is TCP's slow start. Take the classical start, from a window of 1. The sender
sends 1, 2, 4, 8 and 16 packets in its first five round trips, 31 in all. A full pipe would have carried 150 packets in
that time.

On a connection that lasts hundreds of round trips, five slow round trips don't matter. A transfer in this traffic is
much shorter, so the slow start is a large part of it. Take two transfers.

The 1 MiB block is 256 packets. Compare two senders of that block. The first has a full pipe from the start, so it sends
30 packets in every round trip. It finishes the block in 256 ÷ 30 = 8.5 round trips.

The second sender uses slow start. Its first five round trips carry only 31 packets, and after that it also sends 30
packets per round trip. The other 225 packets take 225 ÷ 30 = 7.5 round trips. So the second sender needs 5 + 7.5 = 12.5
round trips. Slow start costs the difference, 12.5 − 8.5 = 4 round trips.

A 64 KiB message is 16 packets. A full pipe sends it in about half a round trip. With slow start, the first four round
trips carry 1 + 2 + 4 + 8 = 15 packets. The last packet leaves at the start of the fifth. So the message takes about
four round trips to send, about eight times as long.

Today's TCP starts from a window of about ten packets and doubles from there. That shortens the wait and doesn't remove
it, as the last column shows.

| | at a full pipe | doubling from 1 | doubling from 10 |
|---|---|---|---|
| a 1 MiB block, 256 packets | 8.5 round trips | 12.5 round trips | 9.5 round trips |
| a 64 KiB message, 16 packets | about half a round trip | about 4 round trips | about 1.2 round trips |

So the start is a choice between two costs. A small start wastes round trips whenever the sender is alone. A start near
a full pipe makes a burst whenever the sender is one of seven. And a sender can't tell which case it's in before its
first acknowledgment comes back.

The transfers in this traffic are short, so a transport for it tends to start near a full pipe. Such a sender needs a
fast correction when it turns out not to be alone. So the burst will happen, and the question is what ends it.

### Seven windows, one port

Start with the ordinary rule and nothing else. To watch it, I'll run a model of the port, one packet time at a time.
Each sender starts with a window of 30. It adds one packet per round trip while no marks arrive, and takes half a packet
off its window for every marked packet. The port marks any packet that finds 4 or more ahead of it.

There's one more assumption. The buffer is large enough to hold the whole queue, so nothing is dropped and the timing is
easy to follow. A smaller buffer would hold part of it, and the rest would be dropped in the first round trip. A drop is
a slower signal than a mark, because the sender learns of it only when the packet is found missing. The section on loss
covers how.

{: .center}
![Seven windows, one port](/images/post36/fig56.png "With marks alone, the queue takes twelve round trips to drain and the windows never settle")

**The queue builds to 180 packets.** While the bursts arrive, the port receives seven packets per packet time and sends
one. So the queue grows by six packets every packet time. When the bursts end, at round trip 1.5, the queue holds 180
packets. The last packet to arrive waits 180 packet times, about 59 µs.

**The windows come down slowly.** Almost every packet that crosses this queue is marked. But a sender cuts only when a
mark reaches it, and marks return no faster than the port sends. The port sends 30 packets per round trip, so 30 marks
return per round trip, about 4 to each sender. At half a packet for each mark, a window loses about 2 packets per round
trip: 30, 28, 26.

**The queue drains at half the port's rate.** Each acknowledgment takes one packet out of flight, and its mark takes
half a packet off the window. So a sender has room for one new packet after every two acknowledgments. The port sends 30
packets per round trip and receives about 15 new ones. The queue falls by about 15 packets per round trip, and it's
first empty at round trip 13.5.

**The windows end below their share.** Each sender's share is 30 ÷ 7, about 4 packets. A window reaches its share at
about round trip 13, while the queue is still over the marking line. Packets sent after the cuts began are still
crossing the queue, and they're marked too. Those are the stale marks from earlier. The window falls to about 2.5 before
the marks stop.

**Afterward the windows never settle.** Each sender adds a packet per round trip while no marks arrive. So the seven
together add seven packets per round trip, to a port that has room for none. The port marks again every few round trips.
Each window swings between about 2 and 7, around its share of about 4.

With two senders, a round trip of growth added two packets. With seven it adds seven, so the port is overloaded again
within a few round trips.

So the ordinary rule does drain the queue, but it takes twelve round trips. For all twelve, every packet to h8 waits in
that queue.

### The receiver knows what a sender cannot

A sender knows three things: its own window, its own round-trip samples, and the marks and losses on its own packets.
None of them tells it how many other senders are active at h8. It can find its share only by sending more than its share
and watching for marks. In an incast, seven senders do that at once.

The receiver knows more:

- h8 knows the rate of its own port.
- It can count roughly how many senders are active, from the connections it's receiving on.
- It sees the total that arrives.

So h8 can divide its port among the senders. It can tell each sender its share in the acknowledgments that it already
sends.

That share has two limits, and something else has to cover each one.

**The share arrives after the first burst.** A sender hears its share in its first acknowledgment. By then its first
window is already in the network.

So the first burst has to be held somewhere. The port's buffer holds what fits. What doesn't fit is dropped and resent,
unless the fabric pauses links or trims packets. The answers below explain both.

What the share changes is how long the queue lasts. A sender that's told its share doesn't have to find it mark by mark.
Its window comes down sooner, so the queue drains sooner. The section on how MetaRoCE handles an incast shows by how
much, on this same run.

**The share covers only h8's port.** h8 can't see the links inside the fabric, so a queue there needs another signal.
The sender's own rule provides it, because a mark or a longer round trip reports a queue anywhere on the route. So a
sender keeps its own rule and follows the share too, and it sends only what both allow.

A queue inside the fabric also has an answer that a queue at h8's port doesn't have. The sender can move its packets to
another route. The next section covers that.

### Five answers to an incast

Every answer is about the round trips after the first burst. The answers differ in who acts, and where.

{: .center}
![Five answers to an incast](/images/post36/fig51.png "Two act at the sender, two at the receiver, and one at the last switch")

**1. The ordinary rule, and nothing else.** Each sender keeps cutting on marks until the seven windows together fit the
pipe. The run above showed how slow that is: twelve round trips to drain the queue at the port.

For all of that time the queue has to fit in the port's buffer, and this answer does nothing to make it fit. So a design
with only this answer relies on the fabric to pause links. A switch whose buffer is filling tells the switch before it
to stop sending, and the burst waits there. DCQCN works this way.

**2. A faster rule at the sender.** The sender keeps the ordinary rule, and adds a shortcut for a window that's far too
large. There are two shortcuts.

The first resets the window in one step. The sender counts how much of its data got through in a round trip or two, and
sets its window to that amount. A sender that counts 4 packets sets its window to 4 at once. NSCC does this, but only
when very little got through and a packet was trimmed or the delay was very long.

The second lets the window go below one packet. A window of half a packet means one packet every two round trips, so the
sender spaces its packets out. That matters when there are more senders than the pipe holds packets. Swift does this.

Neither shortcut prevents the burst. The sender learns that its window is far too large only from the signals that the
burst produces.

**3. A rate stated by the receiver.** The receiver divides the rate of its port by the number of senders it counts. For
seven senders at a 100 Gbps port, that's about 14 Gbps each. The receiver writes the rate into the acknowledgments it
already sends, and each sender turns it into a cap on its window.

The rate is an estimate, because the receiver's count of senders is approximate. And the cap limits how much a sender
has in flight, not when each packet leaves. MetaRoCE does this.

**4. Credit granted by the receiver.** A sender can send only while it holds credit, and every packet spends some. The
receiver hands out credit in small grants, to one waiting sender at a time. It paces the grants at the rate of its own
port. So the senders together can't send more than the port delivers, however many they are.

It's the strictest answer, and it has two costs. The grants are extra packets on the way back. And a new sender can't
wait a round trip for its first grant, so it starts on a guess. Ultra Ethernet does this.

**5. A hint from the last switch.** Some switches trim. When its buffer is full, such a switch doesn't drop the whole
packet. It cuts the packet down to its header and forwards the header. The receiver then knows at once which packet was
cut.

The switch can also write into the header that it's the last switch before the receiver. That tells the sender where the
queue is: at the receiver's port. Every route ends at that port, so sending on another route can't help. The hint says
where the queue is, not how much to send. Ultra Ethernet defines it.

A transport can combine these answers. MetaRoCE keeps the ordinary rule and adds the rate. Ultra Ethernet has a faster
rule, credit and the hint.

## When the Sender Has Several Routes

So far the network has been one port. A fabric has many. In the example here, each host plugs into a leaf switch. Each
leaf has a link up to every spine switch, called an uplink, and every spine has a link down to every leaf.

A packet from h1 to h8 goes up from h1's leaf to a spine, and down to h8's leaf. Any spine will do. So with three
spines, h1 has three equal routes to h8.

**Who picks the route?** The leaf does, for one packet at a time. It computes a hash over a few header fields of the
packet, the addresses and the port numbers. The result picks the uplink. This is called ECMP, for equal-cost multipath.

**What a flow is.** Packets with the same values in those fields get the same hash result, so they all take the same
route. Those packets are a flow. A sender that wants several routes keeps several flows on one connection, each with a
different value in one of those fields.

**What the hash leaves out.** The hash reads header fields and nothing else, so the load on an uplink plays no part. Two
things follow:

- Two flows can land on the same uplink while other uplinks are idle. In the figure, h1's flow and h2's flow both hash
  to the uplink to spine A, and spines B and C carry nothing.
- A sender can't choose a spine. It can only change a flow's value. The new hash result can pick any uplink, including
  the same one.

{: .center}
![Two tiers and a hash](/images/post36/fig52.png "Two flows hashed onto one uplink while the others carry nothing")

So a sender with several flows has two decisions. How much does it send in total? And how much of that does it put on
each flow? A mark can call for a change in either one. Which one depends on where the congested link is, as the next
example shows.

### Two situations with the same number of marks

Give h1 two flows on two routes: flow 0 through spine A, and flow 1 through spine B. Its window is 20, with 10 on each
flow. I'll call a flow's part of the window its share. Say the window also has a cap of 20, so it can't grow past that.

h1 uses the ordinary rule. Each marked packet takes half a packet off the window. Each unmarked acknowledgment adds a
small part of a packet, so a round trip with no marks adds one packet.

Now four of h1's packets come back marked in one round trip. Here are two situations that produce those four marks. They
call for opposite responses.

**A local bottleneck.** h2 sits on h1's leaf, and its flow has hashed onto the same uplink as flow 1. With h2's traffic
there, that uplink has room for about 6 of flow 1's packets per round trip. Flow 1 has 10 in flight, which is 4 too
many. Flow 0's route has room to spare. So the bottleneck is on one of h1's routes only.

**A shared bottleneck.** h3 is also sending to h8. With h3's traffic there, the link into h8's port has room for about
16 of h1's packets per round trip. h1 has 20 in flight, which is again 4 too many. But both of h1's routes end on that
link. So the bottleneck is on every route h1 has.

To keep the counting simple, say that one packet comes back marked for each packet over the room. Then h1 counts four
marks in both situations.

{: .center}
![The same marks, two bottlenecks](/images/post36/fig22.png "Moving window between flows helps only when the bottleneck is on one route")

The count is the same, so the count can't tell h1 which situation it's in. The flows that the marks come back on can. In
the first situation all four are on flow 1. In the second there are two on each flow.

So h1 follows one rule in both situations, and the rule has two parts:

- A cut comes off the share of the flow whose packet was marked.
- Growth goes to a flow whose packets aren't coming back marked or late.

**The local bottleneck.** Four marks take 4 × ½ = 2 packets off the window. All four are on flow 1, so both packets come
off flow 1's share, which is now 8. In the next round trip flow 1 is 8 − 6 = 2 over. Two marks take one packet off, and
its share goes to 7. Within a few round trips it's down to 6, the number its uplink has room for, and the marks stop.

Flow 1's packets also come back late, because they waited in the queue at that uplink. So the growth goes to flow 0, a
packet at a time: 11, 12, 13, 14. The window dips to 18 on the way. After six round trips it's back at its cap of 20,
now divided 14 and 6.

The 6 comes from the uplink, and the 14 comes from the cap. With a cap of 40, flow 0 would grow to 34 while flow 1
stayed at 6. A smaller window would have been the wrong response, because flow 0's route had room all along.

**The shared bottleneck.** The four marks again take 2 packets off the window, which is now 18. This time the cuts come
off both shares. Moving window from one flow to the other would change nothing, because the moved packets cross the same
link. Only a smaller window helps. How the 18 is divided between the flows doesn't matter, for the same reason.

The window then holds at 18. That's 2 more than the link has room for, so 2 packets come back marked in each round trip.
Two marks take one packet off. The 16 unmarked acknowledgments add back 16 ÷ 18, a little less than one. So the window
stays at 18, and it slips to 17 for a round trip now and then.

h1 never had to work out which situation it was in. The same rule gave the right response to each. MetaRoCE's exact rule
comes later, with the protocol itself.

**A third response: a new route for the flow.** Neither response above changes any route. Each flow stays where the hash
put it, and only the shares change. h1 can also give flow 1 a new value in the field that the hash reads. The leaf then
picks an uplink for flow 1 again.

That response costs more, for two reasons. The new uplink is a new hash result, so it can be the same uplink, or another
busy one. And the flow's last packets on the old route can arrive after its first packets on the new route. So a sender
keeps this response for a route that looks broken, or for one that's still congested after its flow's share is almost
nothing.

### A mark with a short delay

That rule looks at each flow on its own. A sender that measures delay has two signals for the same queue, the mark and
the delay. It can also read the two together, on one packet.

**Two lines on one queue.** Each signal starts at its own queue length. A switch marks a packet once its queue is past
the marking line. The delay is the time that queues add to a packet's round trip. It rises with the first queued packet,
but the sender acts on it only once it passes the delay target.

Both lines are settings, so a design chooses which signal comes first. Suppose the switches mark at 4 packets, and the
delay target is 10 µs, which is the delay of 30 queued packets. Then a queue has three ranges:

- Under 4 packets, the sender gets no signal.
- From 4 to 30 packets, the sender gets marks, and the delay is still under the target.
- Over 30 packets, the sender gets both.

So with a low marking line and a high delay target, the mark comes first, while the queue is still short. A design that
uses delay alone, like Swift, sets its target low instead. The Swift example earlier had a target of 1 µs of queue,
which is 3 packets.

{: .center}
![A mark with a short delay](/images/post36/fig45.png "With a low marking line and a high delay target the mark comes first. Together the two signals give four cases")

**Four cases.** An acknowledgment tells the sender two things about one packet: whether it was marked, and whether its
delay was over the target. That gives the four cases in the figure.

Two of them are easy, because the signals agree. With no mark and a delay under the target, the route has no queue past
either line, so the sender grows fast. With a mark and a delay over the target, the queue is deep, so the sender cuts.
The seven senders of the incast are in that case: the last packet is marked, and its delay is 59 µs.

**A mark, and a delay under the target.** The queue on that packet's route is past the marking line and not yet deep.
Take h1 and h3 from the section on delay, each with a window of 20. Ten packets wait at h8's port, so the packets come
back marked, and each one's delay is 3.3 µs.

One acknowledgment doesn't show whether that queue is growing, steady or draining. It also doesn't show whether the
queue is on one busy route or on a link that every route shares. So the sender takes the cheap response, which suits
both. It keeps the window, and it sends the next packets on another route.

If the queue is on one route, the move takes load off that route. If the queue is on a shared link, as it is for h1 and
h3, the move changes nothing. The sender then cuts only if the queue goes on growing until the delay passes the target.
A queue that settles between the two lines keeps marking, and the sender never cuts for it.

**No mark, and a delay over the target.** The two signals disagree: the packet was slow, but no switch marked it. The
sender doesn't cut for a delay that no mark confirms. It still grows, but gently.

NSCC is built on these four cases. [An earlier post](https://dipsingh.github.io/NSCC-Deep-Dive/) goes through it case by
case.

### A few flows, or every packet

How does a sender spread one connection's packets over the routes? There are two ways. The figure shows both for six
packets, numbered 0 to 5.

**A few flows.** Each flow keeps one value in the header field that the hash reads, so its packets stay on one route. In
the figure, flow 0 carries packets 0, 2 and 4 through spine A. Flow 1 carries packets 1, 3 and 5 through spine B.

**Every packet.** The sender gives each packet its own value, picked from a large set. The leaf then hashes each packet
to an uplink on its own, so one connection's packets spread over many routes at once. This is called spraying. In the
figure, packets 0 and 3 go through A, packet 1 through B, and packets 2, 4 and 5 through C.

{: .center}
![A few flows, or every packet](/images/post36/fig43.png "A few flows keep their order and leave a busy route slowly. Per-packet spreading can leave on the next packet and gives up the order")

Now suppose the route through B is congested, as the shading shows. The table sets out how the two ways differ. The
difference that matters most later is what a hole means. A hole is a packet that hasn't arrived when a later one has.

Flow 1's packets all take one route, so they arrive in the order sent: 1, 3, 5. If 5 arrives and 3 hasn't, packet 3 was
lost. With spraying, packet 1 waits on the busy route while packets 2, 4 and 5 arrive on another. h8 sees a hole at
packet 1, but the packet is only late. So a hole doesn't show a loss yet.

| | a few flows, each on one route | every packet picks a route |
|---|---|---|
| leaving a busy route | window moves to another flow over a few round trips, or the flow gets a new value | the next packet is hashed again, and usually takes another route |
| routes in use | at most as many as there are flows | up to all of them |
| order of arrival | in order within a flow, out of order across flows | no order at all |
| a hole in the numbers | a packet was lost | nothing yet, because the packet can be late and not lost |

So spraying reacts sooner, and a hole no longer shows a loss. Either way, the packets of one block now reach h8 out of
order.

### One window, or one for each flow

The last choice is about the window. A connection with four flows can keep four windows, one for each flow. Or it can
keep one window and divide it among the flows, as h1 did above.

**A window for each flow.** This is the simpler design. Each window follows the marks or the delay of its own route, so
a busy route slows only its own flow. The problem appears where the flows meet again on one link.

Here's an example. This time h1 sends to h8 on four flows, and each flow has its own window. The four flows can cross
different spines, but all four end on the one link into h8. h3 sends to h8 as well, on one flow with one window. So five
windows share h8's port.

The port can't tell which host a window belongs to. To the port, these are five senders that follow the same rule. Every
window adds one packet per round trip, and a cut takes more packets from a larger window. So the five windows end at
about the same size, as the section on equal shares showed for two.

The port sends 30 packets per round trip, so each window stays near 30 ÷ 5 = 6 packets.

| | Windows at h8's port | Packets in flight | Part of the port |
|---|---|---|---|
| h1 | 4 | 4 × 6 = 24 | about four fifths |
| h3 | 1 | 6 | about one fifth |

h1 has four times as much of the port as h3, and the only reason is that h1 has four flows. With this design, a host
gets more of a shared port by opening more flows, and the other hosts get less.

**One window, divided.** Now h1 keeps one window for the connection and divides it among its four flows. Two windows
share h8's port, one for h1 and one for h3. They end at about the same size, so each host has about half the port. A
fifth flow wouldn't change that, because it adds no window.

What's left to decide is how to divide the window among the flows, and the two-part rule above is one way.

Multipath TCP met the same problem and chose a third design. It keeps a window for each flow, and a loss on one flow
cuts only that flow's window. But the windows don't grow on their own. Multipath TCP limits their growth as a group, so
that the flows together carry about what one TCP connection would carry. Its specification calls this [coupled
congestion control](https://www.rfc-editor.org/rfc/rfc6356.html). In the example, h1's four windows together would get
about half of h8's port again.

## An Overview of MetaRoCE

A transport for this kind of fabric has seven questions to answer.

1. What does the sender sense, and what does it limit?
2. How does it start, before any feedback exists?
3. In an incast, who works out each sender's share of the port, and how does the sender learn it?
4. What is spread over the routes, and where is the window kept?
5. When one route is congested, what moves first: the traffic or the window?
6. How is a packet placed when it arrives out of order?
7. How is a late packet told from a lost one?

MetaRoCE is one set of answers. It's meant for fabrics where the synchronized bursts of a training job are the normal
traffic. Falcon and MRC are two other sets of answers, and each section below ends with theirs.

### What the application asks of the NIC

MetaRoCE is an RDMA transport. RDMA stands for remote direct memory access. The NIC on one host reads and writes an
application's memory on another host, and neither operating system handles the data on the way.

The sections below use three RDMA terms.

- **Posting.** The application hands its NIC an operation, such as "copy this buffer into h8's memory", and carries on
  with its own work.
- **Message.** The data of one operation is called a message. The NIC cuts it into packets.
- **Completion.** When every packet of a message has been acknowledged, h1's NIC reports a completion to its
  application. Completions come in the order the operations were posted.

The section on what each packet carries introduces the kinds of operation.

### What MetaRoCE replaces

MetaRoCE keeps this model. It runs on the NIC, and it's built for Ethernet fabrics with shallow buffers and many equal
routes. What changes is how the packets travel, and how the two NICs keep track of them.

The RDMA transport in common use today is RoCEv2. In its classic form it does three things that hurt at the scale of a
training cluster.

The first is that a connection travels on one route. The switches hash a connection's packets to one route and keep it
there. Two connections that hash to the same link share it, while a parallel link sits idle.

The second is that RoCEv2 is usually run on a fabric that's kept lossless by pausing links. A switch whose buffer is
filling tells the switch upstream to stop sending. This is Priority Flow Control, PFC. The pause stops all the traffic
of that class on the link, not only the connection that built the queue.

Say h8's port is the full one. Its leaf pauses the spines above it, and packets for h8's neighbors on that leaf wait
there too, though their ports are idle. The pause can also spread upstream hop by hop, as each paused switch fills in
its turn. And every switch has to reserve buffer for the packets already on the wire when its pause arrives.

RoCEv2 has a congestion control as well, DCQCN, which lowers a sender's rate when marks are reported back. It doesn't
remove the pause. A new DCQCN connection can start at the full rate of its link, and the pause holds the burst until the
first cuts arrive.

RoCEv2 can also run with the pause switched off, on a fabric that drops packets. Each drop is then repaired the
expensive way, which is the third point.

The third is that a loss is repaired by resending everything after it. Packets are expected in order. The receiver
discards what arrives after a hole, and the sender goes back to the hole and resends from there. This is called
go-back-N. Over several routes, packets arrive out of order all the time, and each reordering would look like a hole.
That's one reason a connection is kept on one route.

The usual way around the single route is many connections between the same two hosts, so that the hashes spread the
traffic. Each connection then has its own rate, and each learns the network alone. The NIC keeps state for every one of
them, and the software has to split its messages across them.

Newer NICs and switches patch some of this inside RoCEv2. A NIC can resend selectively where both ends agree to, and
some fabrics pick a route for each packet. MetaRoCE's answer is a new transport: it puts the routes, the congestion
control and the streams into one connection.

### What it asks of the fabric

Two things, both standard. Switches mark packets as a queue grows. And switches choose among equal routes by hashing
header fields, so the sender can change a field to change the hash. Nothing else is required: no pause, no switch-side
spraying of packets, no trimming, no telemetry from the switches, no credits. A full buffer still drops packets, so the
transport treats the network as lossy and does its own recovery.

### Four ideas in one connection

MetaRoCE's design has four main ideas. The first gives a connection several routes, and the second sets how much the
sender has in flight. Several routes make packets arrive out of order, and the third and fourth ideas handle that. The
picture numbers them the same way.

{: .center}
![Where each idea lives](/images/post36/fig23.png "One connection from h1 to h8, and the four ideas around it")

**1. Several flows in one connection.** RoCEv2 keeps a connection on one route, because all its packets hash alike.
MetaRoCE divides a connection's packets among several flows, and each flow has its own hash value. That's the value the
flow puts in the header field that the switches hash, so each flow usually gets a different route. h1 can give a flow a
new hash value, and the switches then pick a route for that flow again.

**2. One window, and a cap from the receiver.** h1 keeps one window for the connection, however many flows it has. The
window grows while acknowledgments come back unmarked, and a mark or a loss cuts it. h1 divides the window among its
flows as shares. A cut comes off the share of the flow that carried the mark, so window moves away from a congested
route.

The cap is a second limit, and it's there for an incast. h8 counts the senders at its port and puts a target rate for
each one in its acknowledgments. h1 turns that rate into a cap on its window. So seven senders that start together learn
their rates from the first acknowledgments. Without the cap they would find them slowly, from marks and losses.

**3. Every packet says where it belongs.** Flows on different routes deliver their packets in an order that h8 can't
predict. So each packet names its message, its offset in that message and, where h1 chose the buffer, its address. h8
writes each packet into memory at its place on arrival, so it needs no reorder buffer to hold packets until they're in
order. Each application still gets its completions in the order the messages were posted.

**4. Holes are found per flow and repaired one packet at a time.** One flow's packets take one route, so they arrive in
the order h1 sent them. A hole in a flow therefore means a loss, not a late packet. h8 reports what arrived on each
flow, as a bit vector in its acknowledgments.

h1 resends only the missing packet, where RoCEv2 resends everything after it. The resend goes on the same flow, and the
other flows carry on meanwhile. After a timeout, h1 gives the flow a new hash value before it resends.

Tags are a fifth, smaller idea. A connection can carry several independent streams, called tags, and each has its own
order of completions. So a message that's stuck on one tag doesn't hold back the others. All the tags share the
connection's window and its flows.

### Where each decision is made

| question | who decides | from what |
|---|---|---|
| how much can be in flight | the sender, capped by the receiver | marks and losses on its own packets, and the receiver's target rate |
| which route a packet takes | the sender picks the flow, and the fabric's hash picks the route | the flows' shares, and the header field the hash reads |
| where a packet's bytes go | the receiver | the fields in the packet |
| which packet was lost | the sender | a hole in a flow's bit vector, or a flow's timer |
| what each application is told, and when | each NIC, for its own application | the order of the messages, never the order of the packets |

### The sections that follow

The next sections take the four ideas in turn. They cover the sender's window and its flows, and what the receiver adds
for an incast. Then come where each packet goes and when the application is notified, the packet that didn't arrive, and
tags. The last section names three choices that separate MetaRoCE from the other protocols.

## How the Sender Decides What Can Leave

h1's NIC keeps one window for the connection and divides it across its flows. In steady sending, every packet that
leaves is checked against that window first.

### The three numbers the NIC keeps

Take a connection with one flow first. Three numbers decide whether its next packet can leave. The window is how many
packets the flow can have in flight. In flight is how many it has sent and not yet seen acknowledged. The allowance is
the window minus what is in flight.

A packet can leave only while the allowance is positive. Each packet sent lowers the allowance by one, and each packet
acknowledged raises it by one.

{: .center}
![The three numbers, and a cut below what is in flight](/images/post36/fig24.png "The allowance is the window minus what is in flight. A cut below what is in flight makes it negative")

The picture follows a flow with a window of 8.

**The window is used up.** The flow sends eight packets and stops. Eight are in flight, so the allowance is 8 − 8 = 0.

**An acknowledgment arrives.** One packet has left the network. Seven are in flight, the allowance is 8 − 7 = 1, and one
packet leaves. From then on each acknowledgment lets one packet out.

**The window is halved.** Suppose the window is cut from 8 to 4 as an acknowledgment arrives. Seven packets are still in
flight, so the allowance is 4 − 7 = −3. Three packets more than the new window are already in the network, and nothing
can bring them back.

So the flow sends nothing for a while. Each acknowledgment raises the allowance by one, to −2, then −1, then 0. The
fourth brings it to 1, and a packet leaves. From then on four packets go out per round trip. The negative allowance is
how the NIC keeps count of the packets that a cut leaves in flight.

**Several flows.** The NIC keeps the window once, for the connection, and divides it among the flows. Each flow's part
is its share. Each flow has its own allowance, which is its share minus what that flow has in flight. MetaRoCE's
specification has a name for each of these.

| name | kept for | what it holds |
|---|---|---|
| QWND | the connection | the window: how many packets the connection can have in flight across all its flows |
| FWND | one flow | the share: that flow's part of the window |
| AWND | one flow | the allowance: the flow's share minus what the flow has in flight |

The NIC visits its flows in turn and sends one packet from a flow whose allowance is positive. The flow's record of
unacknowledged packets also needs a free entry, because a NIC must not send a packet that it can't resend. Those two
decide whether a flow can send.

### The rule in MetaRoCE's terms

MetaRoCE's window grows by a fixed amount per round trip. It's cut for every marked packet, with no pause between cuts,
and for every lost packet. Three settings give the amounts.

| setting | what it sets | default |
|---|---|---|
| ε | what the window gains per round trip | 1 packet |
| β | what the window loses for each marked packet | ½ packet |
| λ | what the window loses for each packet found lost | 1 packet |

$$
\hspace{2cm} \Delta\,\text{QWND} =
\begin{cases}
+{\displaystyle \frac{\min(\varepsilon,\ \text{QWND})}{\text{QWND}}}
& \text{for each unmarked packet acknowledged} \\[8pt]
-\beta & \text{for each marked packet} \\[4pt]
-\lambda & \text{for each packet found lost}
\end{cases}
$$

QWND is the window in packets, and ε, β and λ are the three settings. The min caps the growth at one packet for each
packet acknowledged. It matters only when ε is set larger than the window, so at the default ε of 1 it never applies.

**Growth arrives as a fraction.** Each unmarked packet acknowledged adds ε ÷ QWND, as in the baseline rule. With a
window of 20, that's 1/20 of a packet.

So the window is kept as a whole part and a fraction. The whole part is what the flows can have in flight, and the
fraction is growth that hasn't yet added up to a packet.

{: .center}
![The window as whole packets and a fraction](/images/post36/fig27.png "Only whole packets send. The fraction is growth not yet worth a packet")

In the picture the window is 20.2: twenty packets can be in flight, and four acknowledgments have added 4/20. Sixteen
more fill the fraction, the whole part becomes 21, and one more packet can be in flight. A mark works the other way, and
at once. It takes ½ off 20.2 and leaves 19.7, so the whole part drops to 19 on the spot. Growing the half packet back
takes about ten unmarked acknowledgments.

**A cut for each mark.** β is an amount for each marked packet, not a fraction of the window. As a fraction of the
window, the cut is $\beta \times m$. Here $m$ is the fraction of the window's packets that came back marked. With half
of them marked and β = ½, the window loses a quarter.

**Two limits.** Growth is skipped in two cases.

- The flow wasn't window limited: the application had little to send, so the flow wasn't using its whole share. Its
  acknowledgments then don't show that the network has room for more. If the window grew anyway, it would get large
  without ever being used in full, and the next block would leave as one burst.
- The window is at the receiver's cap.

Cuts have a limit too. No cut takes the window below QWND_min, the minimum window, which is a setting.

**When one acknowledgment covers several packets.** The rule is written per packet, but h8 often acknowledges several
packets at once, say every fourth. The sender can't size a cut from one bit that says "some of these were marked". So
the acknowledgment carries a count of the packets h8 saw marked since its last acknowledgment. h1 works out how many
packets the acknowledgment covers from the flow's sequence numbers, and applies the rule once for each.

Take an acknowledgment for 4 packets with 1 of them marked, at a window of 20. The three unmarked packets add 3 × 1/20 =
0.15, and the marked one takes ½. That's a net cut of 0.35 packets.

The reference code published with the specification is coarser. Where any packet in an acknowledgment was marked, it
takes β for each mark and adds nothing for the unmarked ones. For the acknowledgment above that's a cut of ½, not 0.35.

**How big a β.** Take two senders at one port, h1 and h3 into h8, under this rule. Each starts with a window of 20, so
the total is 40, which is 10 packets more than the pipe holds. The port marks any packet that finds 4 or more ahead of
it, and h8 acknowledges every fourth packet. The plot shows the two windows added together, once with β = ½ and once
with β = ¼.

{: .center}
![The size of the cut](/images/post36/fig17.png "A larger cut empties the queue faster and leaves the link idle longer")

**The fall.** Neither window changes for the first 1.2 round trips, because no acknowledgment has come back. Then each
acknowledgment covers four packets, and in the first ones all four were marked. Both runs get nearly the same marks, 20
to 23 for each sender. What differs is how much each mark takes off.

| | β = ½ | β = ¼ |
|---|---|---|
| one acknowledgment with four marks takes | 4 × ½ = 2 packets | 4 × ¼ = 1 packet |
| so one step, for both senders, is | 4 packets | 2 packets |
| the first fall takes the total from 40 to | about 20 | about 29 |
| the total then stays under the pipe for | about eight round trips | less than one |
| the queue after the first fall, on average | about 1 packet | about 2 packets |

**The climb.** After the fall there are no marks. Each window grows by about one packet per round trip, so the total
climbs by about 2. With β = ½ the total has 10 packets to regain, which is why it stays under the pipe so long. The dip
in that line soon after round trip 8 is a cut for 4 marks, after two bursts of four met at the port.

**Above the pipe without a mark.** Both totals spend several round trips above 30 before the next marks arrive. Two
things add up.

- A total over 30 puts packets in the queue, but the port marks only a packet that finds 4 or more ahead. So nothing is
  marked until the network holds 34 packets.
- The plot shows windows, not packets in the network. h8 acknowledges every fourth packet. So a few packets of each
  window are at h8 waiting for their acknowledgment, or are about to be sent. The queue reaches the line only when the
  total is 36 to 39.

A larger cut empties the queue faster and leaves the link idle longer. A smaller cut does less of both.

### One window divided across flows

The window is one number for the connection. Its whole part is divided into one share for each flow, and the shares
always add up to it. Each flow sends within its own allowance, as above. The window grows by ε per round trip for the
whole connection, however many flows it has.

**What a flow has of its own.** Each flow has its own hash value, packet numbers, share of the window and, normally,
round-trip estimate. The hash value travels in the UDP source port by default. The specification calls it the flow's
entropy, and it allows other hashed fields, such as the IPv6 flow label.

**A flow isn't a route.** Two flows can hash onto the same route. And a flow that gets a new hash value can change its
route, but it stays the same flow with the same numbers. A flow isn't tied to a message either. Every flow carries
packets of the same messages.

**A cut comes off the flow that carried the mark.** h8 reports marks for the flow whose packets carried them. When marks
take the whole part of the window down by one, that packet comes off the marked flow's share.

**Growth goes to a flow that isn't congested.** The specification leaves the choice of flow to the implementation, and
its default is the simple one. When unmarked acknowledgments fill the fraction, the whole part grows by one. The new
packet goes to the flow whose acknowledgment filled it, provided that flow was window limited.

Two checks can send the new packet to another flow.

- **The flow's share is at the maximum set for it.**
- **The flow's route is slow.** Every acknowledgment echoes a timestamp, so the sender has a round-trip sample for the
  flow it came on. A flow whose latest sample is slower than the connection's smoothed estimate doesn't get the new
  packet. The specification requires this check, and an operator can switch it off.

In both cases the fraction stays full. The packet goes to the next flow that returns an unmarked acknowledgment and can
take it.

**One congestion event.** h1's two flows hold six packets each, all in flight, so the window is 12 with an empty
fraction. Flow 1's route is the congested one.

| event | the window | flow 0's share | flow 1's share |
|---|---|---|---|
| start | 12 | 6 | 6 |
| an acknowledgment on flow 1 reports two marks, 2 × ½ = 1 | 11 | 6 | 5 |
| ten unmarked acknowledgments, each adding 1/11 | 11 and 10/11 | 6 | 5 |
| the eleventh unmarked acknowledgment, on flow 0, fills the fraction | 12 | 7 | 5 |

The window is back at 12, and one packet of it has moved from flow 1 to flow 0. No packet changed route.

The rule doesn't prefer a flow. If the eleventh acknowledgment had come on flow 1 with a normal round-trip sample, flow
1 would have taken the packet back. So window moves between flows only because of where the marks and the slow samples
arrive.

Over several round trips this gives the two outcomes of the earlier example. A local bottleneck moves window to the
other flow, and a shared one shrinks only the total.

### Sending before any feedback

A new connection has nothing to grow from. Its window and its shares are zero, and the rule above grows the window only
on an acknowledgment. No acknowledgment can arrive until something is sent. So MetaRoCE's fast start sends first and
learns from what comes back.

**The window grows as packets are sent.** In fast start, each packet sent adds one to its flow's share and to the
window. The sender keeps sending this way until one of the exits below.

**Four packets on a flow, then the next flow.** A schedule chooses the flow for each packet, and the specification
describes three. The reference code sends in bursts, four packets by default. The first four packets go on flow 0, the
next four on flow 1, and so on. Once every flow has four, the flows take turns.

Why four at a time and not one? The sender finds a hole in a flow from a later packet on that flow: the later one is
acknowledged and the earlier one isn't. A flow with one packet in flight has no later packet, so a loss on it waits for
a timer.

{: .center}
![Fast start on two flows](/images/post36/fig25.png "Four packets on each flow, then turns, until the first acknowledgment returns")

The picture has two flows and, to keep it short, a round trip of 12 packet times. Flow 0 sends packets 0 to 3, flow 1
sends 4 to 7, and then they take turns. At packet time 12 the acknowledgment for packet 0 returns, and fast start ends.
Each flow has sent six packets, so each share is 6, and all of it is in flight.

From here a flow sends only while it has allowance. Flow 0 sends again at once, because one of its six has been
acknowledged. Flow 1's first acknowledgment is for the packet it sent at time 4, so it arrives at 16, and flow 1 sends
nothing until then. The same rule protects against a bad route. A flow on a slow or broken route gets no
acknowledgments, so it gets no allowance.

**When fast start ends.** Fast start is a guess made with no feedback, so it ends for the whole connection on the first
of four events.

| exit | why |
|---|---|
| an acknowledgment arrives on any flow while data is still waiting to be sent | a round trip has passed, and feedback now exists |
| an acknowledgment arrives with a nonzero count of marked packets | the route is already congested |
| the window reaches the cap | the window is as large as it can be. Without a cap from the receiver this is a setting |
| an estimated round trip has passed since fast start began, with data still waiting | a bound on how long the sender transmits with no feedback at all |

Running out of data isn't an exit, and the specification advises against making it one. A message that was fully sent
before its first acknowledgment returned taught the connection nothing about capacity. So the connection stays in fast
start for the next message. Otherwise one small message would leave it with a small window.

**How large the window is at the end.** That depends on how fast the sender's own link is, on how long the first
acknowledgment takes to return, and on which exit comes first. The route's capacity doesn't enter into it. On 100 Gbps
links with a 10 µs round trip, a sender has 30 packets out by the time its first acknowledgment returns. That's one
pipe. For one sender alone that's exactly right, and nothing queues.

Seven senders in fast start together each have 30 out. That's the 860 kB that arrived at h8's port in one round trip.
The exit doesn't undo the burst.

**An idle connection doesn't start over.** It keeps the window it had. It goes back to zero and to fast start in two
cases only. One is a setting that restarts it after a given idle time. The other is a NIC that has discarded the
connection's window.

### When another flow is opened

Fast start reaches only as many flows as its schedule gets to before it ends. Flow 0 always exists. The others are
opened later, one at a time, as the window grows.

Why not open them all at the start? Each flow has two costs. A flow with a small share can't show a hole, so a loss on
it waits for a timer. And each flow takes memory in the NIC for its packet numbers, its record of unacknowledged
packets, its round-trip estimate and its timers.

**When a flow is added.** The specification's recommended test uses a target for the average share. A flow is added
while the window is large enough to give that average to one more flow.

$$
\hspace{2cm} \text{target average share} \times (\text{flows} + 1) < \text{window}
$$

Flows is the number of flows in use now. The connection must also have fewer flows than the maximum set for it. Take a
target average of 12 and a window of 50. Three flows are too few, because 12 × 4 = 48 is below 50. Four are enough,
because 12 × 5 = 60 isn't.

{: .center}
![When a flow is added](/images/post36/fig26.png "A flow is added while the average share times the flows plus one is below the window, up to a maximum number of flows")

**Which flow, and how it grows.** The specification recommends the lowest-numbered flow available, and it gets a new
hash value. The new flow starts with a share of zero. It takes the window's next increments until its share reaches
four, or until a mark arrives on it.

**When a flow is removed.** A flow is removed once its share is cut to zero. The one exception is a cut that would take
the window below QWND_min. A removed flow keeps its next packet number, so it continues its sequence on its return.

### How Falcon and MRC answer the same questions

MetaRoCE is one of three recent transports that put several routes under one connection. The other two are Falcon and
MRC. Falcon is Google's hardware transport, and its congestion control is Swift.

MRC is the Multipath Reliable Connection transport, published through the Open Compute Project in 2026. Its congestion
control is NSCC, which it adopts from Ultra Ethernet. So MRC names the transport here, and NSCC names the algorithm that
sets its window. MRC's specification recommends NSCC, and it lets a vendor supply another algorithm.

This section answered four of the seven questions for MetaRoCE. Here are all three sets of answers.

**What is spread over the routes, and where is the window kept?**

{: .center}
![What is spread over the routes](/images/post36/fig42.png "MetaRoCE and Falcon keep a few flows on their routes. On a fabric that hashes, MRC lets every packet pick a hash value")

| | MetaRoCE | Falcon, with Swift | MRC, with NSCC |
|---|---|---|---|
| what is spread over the routes | a few flows, each kept on its route | up to four flows, each kept on its route | every packet, which picks one of many hash values on a fabric that hashes |
| where the window is | one for the connection, divided into a share for each flow | one for each flow, and the connection's window is their sum | one, which several connections to the same destination can share |

**Falcon is the most like MetaRoCE.** It also keeps a few flows, each held to one route, and it also tracks what each
flow has in flight. Falcon's flows differ in the IPv6 flow label, which is the field its switches hash. MetaRoCE's flows
differ in the UDP source port by default.

The difference is which window the rule changes. Falcon runs its rule once for each flow, on that route's delay, and the
rule changes that flow's window. The connection has a window too, but no rule sets it. It's the sum of the flow windows.
Falcon keeps one more window for the connection, which follows how full the receiver's buffers are.

A packet leaves in two steps. First it has to fit under the sum. Then Falcon's scheduler sends it on the flow with the
most room, which is the flow's window minus what the flow has in flight. Falcon calls that room the open window, and
it's the allowance of this section.

In MetaRoCE the rule changes the connection's window, and the shares are a division of it. MetaRoCE's specification
describes a design like Falcon's, without naming it, and chooses the other. So more flows don't make a MetaRoCE
connection grow faster, which was the point of the earlier example.

**MRC keeps one window and no shares.** Every packet picks a hash value, so MRC has no flow to give a share to. That's
its mode for a fabric that hashes. It has two other modes, in which the NIC picks the route. In one the NIC picks the
route up to the top tier of switches, and ordinary routing carries the packet down. In the other the NIC gives the whole
route, as a source route.

**What does the sender sense, and what does it limit?** All three limit a window. They differ in what makes it grow and
shrink.

- **MetaRoCE** counts marks and losses, as this section showed.
- **Swift** measures delay. Its rule is the one from the two-sender example, with its moving target, run once for each
  flow.
- **NSCC** reads the mark and the delay together, in the four cases of the earlier picture. Of those four, only a mark
  with a delay over its target cuts the window. A trim, a timeout and Quick Adapt cut it too.

MetaRoCE never sizes a cut by the delay. Its congestion control uses the round trip for two smaller jobs. One is to pick
which flow takes the growth. The other is to turn the receiver's target rate into a cap.

NSCC's target is high. The Ultra Ethernet simulator, htsim, sets it to the network's round trip, or to three quarters of
that where the switches trim. So a mark comes first, and MRC's specification calls the mark the leading signal and the
delay the lagging one.

**Routes of different length.** A longer route has a longer round trip even with no queue, so a delay target has to
allow for it. The two designs that use delay do that in opposite ways.

Swift estimates the empty route from the hop count, as described earlier. Falcon's receiver keeps that count for each
route.

NSCC measures the empty route instead. It keeps the smallest round trip it has seen, and a packet's delay is its round
trip minus that. That needs nothing from the receiver. But a queue that never clears gives NSCC no sample of the empty
route, so its estimate can stay too high.

MetaRoCE has no delay target to adjust. A mark is set on a queue at a switch, so the length of the route doesn't change
when it comes. What's left is the bias from earlier: growth per round trip favors the shorter route. The receiver's
target rate removes that bias for an incast, because a rate is the same whatever the round trip. For the rest, the
specification's optional programmable congestion control suggests scaling ε with the round trip.

**When one route is congested, what moves first?** MRC moves the traffic and leaves the window alone, unless the delay
is over its target as well. Falcon and MetaRoCE shrink the congested flow's part of the window, and the traffic follows.
The three also range from a route that can change on every packet to a route that's almost never changed.

| | how a busy route is spotted | the first response | when traffic changes route |
|---|---|---|---|
| MRC | a mark names the hash value | that hash value is skipped for a while. The window is cut only if the delay is over the target too | on the next packet, after one mark |
| Falcon | each flow measures the delay of its own route | that flow's window shrinks, and the next packets go to the flows with more room | after several congested round trips in a row, when the flow gets a new label |
| MetaRoCE | by which flow the marks arrive on, and by each flow's own round-trip sample | the window is cut, the cut comes off the marked flow's share, and growth goes to the other flows | after a timeout, or once marks have left the flow almost no share |

**MRC** reacts within a few packets. The cost is that its packets arrive out of order all the time.

How does it choose the hash values to skip? In the Ultra Ethernet simulator each hash value carries a penalty count. A
mark adds 1, an ordinary trim adds 4, and a timeout adds the maximum. The sender skips a value that has a penalty. Each
time it picks a value, it lowers the penalty of the first value that it skipped. So a larger penalty keeps a value out
for longer.

**Falcon** needs no decision for its first response. A flow on a slow route gets its acknowledgments late, so it has
little room. The scheduler sends the next packets on the other flows.

**MetaRoCE** is the slowest to give up a route, and that's deliberate. A mark means a queue on a route that works, so
the answer is fewer packets there, and the route itself is kept.

**How does it start, before any feedback exists?** MetaRoCE's fast start grows the window with each packet sent, and has
about one pipe in flight when the first acknowledgment returns. NSCC begins with its window already at its maximum. In
the Ultra Ethernet simulator that's 1.5 times the pipe, about 45 packets in the running example. Swift's paper says the
first window matters little there, because its flows are long-lived.

So MetaRoCE and NSCC both send about a pipe before any feedback exists, because a block is too short for slow start.
Both rely on what comes next to correct the burst.

The sender now has a total, a way to divide it across routes, and a way to begin. What it can't know is how many other
senders are converging on h8. That has to come from the receiver.

## How MetaRoCE Handles an Incast

h8 can count the senders that are sending to it. It turns that count into a rate for each sender, and writes the rate
into its acknowledgments.

This is MetaRoCE's answer to an incast: a rate stated by the receiver. The specification calls it receiver-driven rate
limiting, and it's a mechanism apart from the window's rule. The window's rule still responds to marks and losses, on
any link. The receiver's rate deals with what only h8 can see. That's too many senders at its port, or a sender faster
than h8 itself can take in.

### A target rate in the acknowledgment

Seven senders are sending to h8, and its port takes 100 Gbps. A fair rate for each is 100 ÷ 7 = 14.3 Gbps. h8 rounds
that up to 15 Gbps and tells each sender, and that number is the sender's target rate.

{: .center}
![Divide the port by the senders](/images/post36/fig28.png "The port's rate divided by the senders h8 counts, rounded up to whole Gbps")

$$
\hspace{3cm} \text{target rate} = \left\lceil \frac{\text{link rate}}{\text{senders counted}} \right\rceil + \text{offset}
$$

- **The link rate** is the rate of h8's working ports, in Gbps. The brackets round the result up to a whole Gbps.
- **The senders counted** is h8's estimate of how many connections are sending to it. One way is to count every
  connection that's in the middle of a message. Another way leaves out the connections that are about to finish, which a
  sender signals in its last packets. Both ways miss a sender that's between two messages. A third way counts every
  connection with a receive posted, and that count errs high.
- **The offset** lets h8 correct the rate from what it sees at its port. If many arriving packets are marked, the last
  rate was too high, and h8 can lower the offset. If the port is lightly used and nothing is marked, the rate was too
  low, and h8 can raise it. The specification leaves the computation to the implementation.

The target rate is carried in a field of the acknowledgment, so it needs no packet of its own. The specification
recommends one more limit: the rate is never more than h8 can process for one connection.

Rounding up has a cost. Seven targets of 15 Gbps add up to 105, and the port has 100.

### From a rate to a cap on the window

A sender limits packets in flight, not a rate, so it has to turn the target rate into a number of packets. The round
trip does that. To send at a given rate, the sender must keep rate × round trip in flight. The pipe was worked out the
same way: 100 Gbps × 10 µs is 30 packets. Here the rate is the target rate.

{: .center}
![From a rate to a cap](/images/post36/fig29.png "The target rate times the round trip, read in bits, then bytes, then packets")

15 Gbps for 10 µs is 150,000 bits. That's 18,750 bytes, or 4.58 packets of 4096 bytes. The sender uses that number as a
cap on its window. The window holds a whole number and a fraction, so a sender can keep the cap as 4.58. The reference
code rounds it up to a whole packet, which is 5 here. The descent that's worked by hand below uses 5.

$$
\hspace{2cm} \text{cap} = \max\Big(\text{minimum window},\ \ \frac{\gamma \times \text{target rate} \times (\text{round trip} + \omega)}{\text{packet size}}\Big)
$$

The cap is what the specification calls QWND_max, and the minimum window is QWND_min. γ is a setting of 1 or a little
more, which loosens the cap, and the specification expects 1 to work best. ω is a fixed extra delay, for the time a
packet spends inside the NIC. The packet size is in bits, 4096 × 8 here. With γ = 1 and ω = 0 the cap is the 4.58
packets above. If h1's own ports can send less than the rate h8 states, h1 uses its own rate in the formula.

Two rules follow. The window must not grow above the cap. And when the cap falls below the window, the window must come
down.

**Why a rate, and not a window?** h8 doesn't know the sender's round trip. The same 15 Gbps needs 4.58 packets in flight
at 10 µs, and 9.16 at 20 µs.

**Which round trip?** The specification gives two choices.

- **The connection's average.** The sender samples the round trip on every flow, once every so many packets, and
  averages all the samples. A faster flow sends more packets, so it gives more samples, and the average is weighted
  toward it. The average includes the time packets wait in queues. So it's longer than 10 µs while a queue lasts, and
  the cap is looser for as long.
- **The smallest round trip the connection has seen.** It doesn't grow while a queue builds, so the cap stays tight. But
  it's the right number only where that smallest sample crossed an empty network.

The descent worked by hand below uses the smallest round trip, 10 µs. The model run after it tries both.

### Coming down to a lower cap

When another sender starts, h8's count goes up and every target rate falls. A sender's cap can then be below its window.
The sender can't recall packets that are in flight. What it can do is send fewer new packets than it gets acknowledged.
How many fewer depends on how far the window is above the cap.

| where the window is | for each packet acknowledged | what is sent |
|---|---|---|
| above twice the cap | the window falls by one packet | nothing |
| above the cap, up to twice the cap | the window falls by half a packet | one new packet for every two acknowledged |
| at or below the cap | nothing is taken off for the cap | the usual rule applies, and growth stops at the cap |

{: .center}
![Coming down to a lower cap](/images/post36/fig30.png "Above twice the cap nothing is replaced. Between the cap and twice the cap, one packet in two")

Take one of the seven senders. Fast start has left it with 30 packets in flight, and its first acknowledgments tell it
15 Gbps, a cap of 5. Twice the cap is 10, and 30 is above that. So the next 20 acknowledged packets aren't replaced, and
the window falls from 30 to 10. From there one packet in two is replaced, and ten more acknowledged packets take the
window from 10 to 5. That's 30 acknowledged packets in all.

Thirty acknowledged packets take time. The port sends 30 packets in a round trip, shared by seven senders, so each
sender has about four packets acknowledged per round trip. The descent takes about seven round trips.

Why not set the window straight to the cap? It wouldn't take anything out of the network, because the packets are
already in flight. And if the cap rises again, the window would have to grow back from further down.

### What the cap does to the queue

Here's the seven-sender run without the cap, and with each of the two caps. I'm again assuming a buffer large enough to
hold the whole queue. The model counts the pipe as exactly 30 packets, so its cap with no queue is 15% of 30, which is
4.5.

{: .center}
![Seven senders, with and without the cap](/images/post36/fig46.png "The peak is the same. Either cap empties the queue sooner, and the cap from the smallest round trip soonest")

**The peak is the same in all three runs.** No target rate can arrive before the first acknowledgment, so the cap can't
change the first burst. The queue reaches 180 packets each time.

**The cap decides how fast the queue drains.** With marks alone, a window loses half a packet for each marked packet,
and the queue lasts until round trip 13.5. With the cap from the smallest round trip, a window loses a whole packet for
each packet acknowledged, and later half a packet. The queue is gone at round trip 8.7. Fewer packets are marked too,
245 against 391, because the queue is there for less time.

**The cap from the averaged round trip falls between.** Both caps use the same target rate, and at first they cut alike.
But the queue stretches the round trip, so the average climbs and this cap loosens. Between round trips 5 and 6 it stops
cutting. The marks drain the rest of the queue, by round trip 10.9.

Why does it stop? The seven target rates add up to 105 Gbps, a little more than the port's 100. So once the average has
caught up with the queue, rate × round trip comes to more than the senders have in flight.

### The cap and the marks together

The sender now has two signals, the marks and the cap. Three rules combine them.

- **Above the cap, the sender ignores marks.** Both signals mean the window is too large, and the cap also gives the
  amount. Cutting for both would cut too far. The specification recommends this, and the reference code follows it. In
  the run with the smallest round trip, 210 of the 245 marked packets were ignored.
- **At or below the cap, marks count again.** The queue from the first burst is still draining, so late marks can take
  the window below the cap for a while.
- **Growth stops at the cap.** An unmarked acknowledgment that would take the window past the cap takes it to the cap.

What's left once the first queue is gone? In the model, both caps come down to about 4.5 packets. A sender can have only
whole packets in flight, so each one ends up holding 4. Seven fours are 28, two under the pipe. So 28 packets are in
flight, nothing waits, and the link runs at 28 ÷ 30 = 93%. With marks alone the windows never settle, and the port goes
on marking.

That result depends on rounding. The rate is rounded up to a whole Gbps. The model then keeps the cap's fraction, and
the window comes down to 4 whole packets. The reference code rounds the cap up to 5. Seven fives are 35, which is 5 over
the pipe. So a short queue stands at the port, and the marks make the correction that's left.

This is the idea that sets MetaRoCE apart. The one host that can see every sender states each sender's share of the
port.

### A floor under each flow

A cap can be too small to keep every flow in use. With a cap of 5 packets and six flows, at least one flow ends with no
share at all. Which flows give up their shares? The cap's cuts don't choose. Each cut comes off the share of the flow
whose acknowledgment arrived.

So MetaRoCE chooses by flow number. The low-numbered flows keep a floor under their shares, and the high-numbered flows
are the ones that can go to zero.

**The rule.** The floor is a setting, a number of packets, which the specification calls fwnd_floor. While a flow keeps
its floor, the cap can't cut its share below that number. A flow keeps its floor while the cap has room for it.

$$
\hspace{3cm} \text{flow } f \text{ keeps its floor while} \quad (f + 1) \times \text{floor} \le \text{cap}
$$

$f$ is the flow's number, starting from 0. So $(f + 1) \times \text{floor}$ is what flows 0 to $f$ need for their
floors. Flow 0 always keeps its floor, whatever the cap.

{: .center}
![A floor under each flow](/images/post36/fig31.png "With a floor of 2 and a cap of 5, flows 0 and 1 keep their floor. The other flows can be cut to zero")

**An example.** The figure has six flows, a floor of 2 and a cap of 5. Each stack is a flow's share, and the shares add
up to a window of 10. The rows under the stacks work out the test for each flow. Flows 0 and 1 keep their floor, because
two floors need 4 packets and the cap is 5. Flow 2 doesn't, because three floors need 6.

So what can the cap take? From flow 0, the one packet above its floor. From flows 2 to 5, everything. That's six
packets, and the window has to fall by five, from 10 to 5. So the cuts stop with one of the six still in place. The
window is then at the cap: two floors of 2, and one more packet.

The floor stops only the cap's cuts, not a cut for a mark. And it doesn't raise a share that's already under it.

This is the test as the reference code applies it. The specification's text has another test: the window is more than
$f \times \text{floor}$. That form can leave the window above the cap when every flow is at its floor, and the reference
code changed it for that reason.

### How the other transports handle an incast

MetaRoCE answers an incast with a rate from the receiver. The other transports pick other answers from the earlier
section. Swift and NSCC each add a shortcut at the sender, and Ultra Ethernet lets the receiver hand out credit. DCQCN
has no shortcut. Paused links hold its burst, and its cuts come at most once every 50 µs, about five round trips apart.

{: .center}
![Three shortcuts for an incast](/images/post36/fig53.png "Space the packets out, reset in one step, or send only on credit")

**Swift, in Falcon, lets the window go below one packet.** Take sixty senders, twice as many as the pipe holds packets.
Each sender's share of the pipe is half a packet, so each sends one packet every 20 µs. Together they send exactly what
the link can carry, so no queue has to stand at the port. Their packets still arrive together by chance, and about five
wait on average. Sixty MetaRoCE senders can't go below one packet each, so 60 packets stay in flight and 30 always wait.

**NSCC, in MRC, resets the window in one step.** The reset is called Quick Adapt. The sender counts how many of its
packets reach h8 in a fixed time. The time is one round trip plus NSCC's target delay. Suppose that count is very small,
and a packet was trimmed or the delay was very long. Then the count becomes the window.

Take fifteen senders that each start with a window of 45 packets, and a target delay of 10 µs. The fixed time is 10 + 10
= 20 µs. The port sends 60 packets to h8 in 20 µs, which is 4 from each sender. So each sender's count is 4, and every
window goes from 45 to 4 at once. Fifteen windows of 4 fill the pipe and hold the queue at the target delay.

Quick Adapt is for large incasts. In the Ultra Ethernet simulator, a very small count is under an eighth of the largest
window, about 6 packets here. The seven senders of the running example each have a count of about 9, so they get no
reset. After a reset, the sender ignores marks and trims until its earlier packets are accounted for.

Where switches trim, NSCC also uses the hint from the last switch. A last-hop trim doesn't count against the route.

**Ultra Ethernet adds credit from the receiver.** It's a second congestion control called RCCC, for Receiver
Credit-based Congestion Control, and MRC leaves it out. A new sender starts with credit for a full window, and the first
packet back from h8 cancels what's left. Credit protects h8's port only, so the Ultra Ethernet paper recommends running
NSCC along with it.

Falcon and MRC also take a signal from the receiver. Each lets the receiver shrink a sender's window when the receiver
itself can't keep up. Neither receiver states a share of its port.

**Falcon can also ask the switches.** It can carry CSIG, short for Congestion Signaling. In one use, each switch on the
route writes its spare capacity into a header field if it has less than the field already shows. The receiver sends the
value back. So the value covers every link on the route, provided every switch writes the field.

MetaRoCE asks nothing of its switches beyond marks and hashing, so it has no trimming and no hint from the last hop. A
mark at h8's port looks like a mark anywhere else.

How much a connection sends is now decided: the sender's window sets it, divided across the flows and held under the
receiver's cap. What's left is what each packet has to carry, so that h8 can place it the moment it arrives.

## What Each Packet Carries

Several routes are how a connection gets around a congested link. They're also why its packets arrive out of order. A
transport that spreads its packets needs a new way to place them, and a new way to find a loss.

MetaRoCE's way starts at h8. Its NIC keeps no reorder buffer and writes every packet into memory the moment it arrives.
So each packet has to say where it belongs, whatever arrived before it.

### Three messages on two flows

RDMA has several kinds of operation, and two of them matter here.

- **A WRITE** copies a buffer on h1 into a buffer on h8. h8's application takes no part, and it doesn't see the WRITE
  arrive.
- **A SEND** is a message for h8's application. It lands in a buffer that the application posted beforehand, called a
  receive.

h8's application has to learn that the data is there, and RDMA has two ways to tell it. One is a WRITE with an immediate
value, which notifies the application when it lands. The other is a SEND after the WRITEs, and this example uses that
one.

So h1 sends its block as two WRITEs, W0 and W1, and then a SEND that says "ready". h1 posts all three together and waits
for none of them. Each WRITE is 128 packets, but four are enough to show the idea. The SEND is one packet.

h1 has two flows, and its NIC puts one packet on each flow in turn. So W0's first packet goes on flow 0, its second on
flow 1, its third on flow 0, and so on.

{: .center}
![Three messages on two flows](/images/post36/fig32.png "Each flow carries every other packet of the two WRITEs, and the SEND follows")

Within one flow the packets arrive in the order they were sent. Across the two flows there's no order. Flow 1's route
can be shorter, and then its packets overtake flow 0's. And a packet that's lost and resent arrives after packets that
were sent later.

### What a packet must say

Say W1's third packet reaches h8 before W1's second, which travels on the other flow. h8 has to write its 4 KiB at the
right place without waiting. Later, h8 has to know when W1 is whole. The order in which the packets arrive answers
neither question.

RoCEv2 numbers all of a connection's packets in one sequence. Each packet also says whether it's the first, a middle one
or the last of its message. So a packet goes right after the one before, and that works only when the packets arrive in
order.

MetaRoCE has each packet say what it carries, not when it was sent. h8 has four questions about a packet, and a field
answers each.

| h8's question | the field that answers it |
|---|---|
| which message is this? | MSN, the message sequence number |
| which buffer does the message go to? | the address and the key that h1 put in its WRITE |
| where in that buffer? | POSN, the packet's position in its message, counted from 0 |
| how much makes the message whole? | the message length |

The MSN counts the messages in the order they were posted, so W0 is 0, W1 is 1 and the SEND is 2. The key is what h8
handed out when it made that memory available, and h8 checks it before it writes anything. Every packet of a WRITE
carries the same MSN, address, key and length. Only the POSN differs from packet to packet.

{: .center}
![What W1's third packet says](/images/post36/fig33.png "The packet names its message and its position, so h8 can write it wherever it arrives in the order")

$$
\hspace{3cm} \text{byte offset in the message} = \text{POSN} \times 4096
$$

4096 is the payload size in bytes, which both ends agree on before the first request. W1's third packet has POSN 2, so
h8 writes its data 2 × 4096 = 8192 bytes into W1's buffer.

W1 is four packets here, so h8 expects POSNs 0 to 3. W1 is whole when four different POSNs have landed. The packet with
POSN 3 holds the last position, but it doesn't have to be the last to arrive.

Two limits follow. Every packet is full size except the last one of a message. And the POSN field has 16 bits, so a
message has at most 65,536 packets, which is 256 MiB. A larger transfer is split into several messages.

### Which receive a SEND consumes

A SEND's packets carry an MSN and a POSN, but no address. The data goes into a receive, and h8's application can have
several posted. Receives are used in the order they were posted. The first message that consumes a receive lands in the
first one, the second in the second, and so on. The application counts on that when it decides what each buffer is for.

The MSN doesn't say which receive that is. The SEND here is MSN 2, yet it consumes the first receive, because the two
WRITEs consumed none. One way is for h8 to count the earlier messages that consumed a receive. But packets arrive in any
order, so h8 would have to hold a packet until the earlier ones arrive. That's a reorder buffer again.

So the packet carries the answer in one more field, the CSN, the completion sequence number. The CSN counts only the
messages that consume a receive, in the order they were posted. So the SEND is CSN 0 while it's MSN 2.

{: .center}
![Which receive the SEND consumes](/images/post36/fig34.png "The two WRITEs consume no receive, so the SEND is the first message that does")

Now picture two SENDs, S0 and S1, with two receives posted. S0's packets are lost and resent, so S1's arrive first. S1's
packets say CSN 1, so h8 puts them in the second receive, and the first receive stays empty for S0.

A WRITE with an immediate value carries a CSN too. Its data goes to the address that h1 named, like any WRITE. But h8
notifies its application of it, with a 32-bit number that the two applications agreed on, such as a block number. That
notice consumes a receive.

| operation | where its data goes | consumes a receive | h8's application is notified |
|---|---|---|---|
| WRITE | the address h1 named | no | no |
| SEND | the buffer of its receive | yes | yes |
| WRITE with immediate | the address h1 named | yes | yes, with the immediate value |

### Written in any order, reported in order

An RDMA application doesn't watch its data arrive. The NIC moves the data, and then reports a completion. h1's NIC
reports one for each message: W0, W1, then the SEND. h8's NIC writes the two WRITEs into memory and reports nothing. It
reports only the SEND, "ready".

So when is it safe to tell the application? Suppose the SEND's packet reaches h8 while W0 still has a hole. If h8's NIC
said "ready" now, the application would read a block with a hole in it.

So each NIC reports in the order h1 posted the messages, never ahead of an earlier one. h8 says "ready" only when both
WRITEs are whole. h1 reports W1 as done only after W0. This is MetaRoCE's ordered mode.

The data doesn't wait for any of this. Every packet is written into memory the moment it arrives, and only the
completions wait. TCP would hold the data itself behind the hole. The figure shows how long the completions wait when
W0's third packet is lost and its resend arrives 8 packet times late.

{: .center}
![Ordered or unordered completion](/images/post36/fig35.png "In ordered mode W1's completion waits for W0's. In unordered mode it does not")

- **W1** is whole at packet time 8, and h1 has its last acknowledgment at 10.
- **W0** is whole only at 11, and h1 has that acknowledgment at 13.
- **So h1 reports W1 at 13**, three packet times late, because of a packet of W0.

That wait is right for the block. For a small message posted behind an unrelated transfer, it's a delay for nothing.
MetaRoCE has two ways around it.

- **Unordered mode.** Each message is reported as soon as it's whole, so W1 is reported at 10. The application marks the
  few messages that still have to wait.
- **Tags.** A connection can carry independent streams, called tags. A late packet on one tag holds back only that tag's
  completions.

h8 keeps track of all this with one number: the last message up to which every message is whole. It's called the
delivered prefix, and every acknowledgment carries it.

### How Falcon and MRC place a packet

Falcon and MRC spread their packets over several routes too. Both put the answer to "where does this go" in the packet,
as MetaRoCE does.

| | MetaRoCE | Falcon | MRC |
|---|---|---|---|
| what places a packet | MSN and POSN, and the address in a WRITE | an address in each packet of a WRITE, a byte offset in each packet of a SEND | an address in each packet |
| which receive a message consumes | the CSN | a number in each SEND that does the CSN's job | a count of WRITEs with immediate |
| operations carried | SEND, WRITE, READ and atomic operations | the same four, in its strongly ordered mode | WRITE, with or without immediate |

Falcon's RDMA layer has three modes.

- **Weakly ordered** is MetaRoCE's ordered mode: data in any order, completions in order.
- **Unordered** is close to MetaRoCE's unordered mode.
- **Strongly ordered** places data in order too. The receiver holds packets that arrive early, in the reorder buffer
  that MetaRoCE does without.

The strongly ordered mode runs on an ordered Falcon connection, and the other two run on an unordered one. MRC carries
no SEND, so only a WRITE with immediate consumes a receive. Its specification also recommends doing without a reorder
buffer.

Every packet so far arrived, late or not. What does h1 do when one doesn't?

## The Packet That Did Not Arrive

W0's third packet is lost in the fabric. h8 can't report a packet it never saw, and h1 knows only that one
acknowledgment hasn't come back. So how does h1 find out that the packet is lost? And what does it resend, and where?

### Two names for one packet

A missing acknowledgment isn't yet a loss. The packet can be in h8's memory, with its acknowledgment late or lost. So h1
needs a way to decide that a packet is lost, quickly and without false alarms. It also needs to know which data to
resend.

A hole can only be seen in a sequence of numbers. So which packets does a transport number together? The message's own
numbers don't work, because a message's packets travel on several flows and arrive in any order. MetaRoCE numbers each
flow's packets, because a flow's packets take one route and arrive in order. A hole in a flow's numbers then means that
a packet was due and hasn't arrived.

That number is the FSN, the flow sequence number. Each flow counts its own packets in the order it sends them, whatever
message each one belongs to. MetaRoCE numbers the flow, not the connection, and the rest of this section follows from
that choice.

Every packet now has two names. Its data name is the MSN and the POSN, which say what it carries. Its flow name is the
flow and the FSN, which say which transmission it was. h1 keeps a record for each flow that ties the two together.

| | FSN 0 | FSN 1 | FSN 2 | FSN 3 | FSN 4 |
|---|---|---|---|---|---|
| flow 0 | W0, POSN 0 | W0, POSN 2 | W1, POSN 0 | W1, POSN 2 | the SEND |
| flow 1 | W0, POSN 1 | W0, POSN 3 | W1, POSN 1 | W1, POSN 3 | |

The lost packet is flow 0's FSN 1. Both flows have an FSN 1, and they're different packets.

{: .center}
![Two names for one packet](/images/post36/fig36.png "h8 reports the hole as a flow and an FSN, and h1's record turns that back into the data to resend")

### What the acknowledgment says

An acknowledgment is about one flow. Three fields give h8's view of that flow. Together they're a selective
acknowledgment, often shortened to SACK.

| field | what it says |
|---|---|
| CumulativeFSN | h8 has every packet up to this number |
| the bit vector | one bit for each of the next 256 packets: 1 for a packet h8 has, 0 for one it doesn't |
| MaxFSN | the highest number h8 has, so the bit vector matters only up to here |

A 0 with a 1 after it is a hole. Most of the time there's none. MaxFSN then equals CumulativeFSN, and h8 sends the two
numbers without the bit vector.

In the example, flow 0's FSN 2 arrives and FSN 1 hasn't. h8's acknowledgment says CumulativeFSN 0, MaxFSN 2 and the bits
0 1. FSN 1 is missing, and FSN 2 is there.

### When h8 acknowledges

h8 lets one acknowledgment cover several packets, which saves packets on the way back. So can a hole sit unreported
while h8 waits? No. The specification lists four cases where h8 must acknowledge, and a hole is one of them.

- **A packet arrives out of order.** That's FSN 2 arriving while FSN 1 hasn't.
- **A packet asks for it.** h1 sets a bit in the header on the last packet of a window or a batch, and on every resend.
  It also sets it on every packet while a flow's share is under about 4, so a small window still gets prompt feedback.
- **A packet arrives outside h8's window.** It's one that h8 has already acknowledged, or one far ahead of what h8
  expects. The acknowledgment then restates what h8 has.
- **The count of marked packets is about to pass 15.** That's the most its field can hold.

The specification sets a target of 2 µs. Within that time h8 sends the acknowledgment, or replaces it with a newer one.

So a loss with packets behind it is reported fast. The first packet behind the hole starts the report. Every later
packet on that flow is out of order too, so each acknowledgment shows the same hole. If one acknowledgment is lost, the
next one says the same thing. What can't be reported this way is a loss with nothing behind it, and that case needs a
timer.

h8 doesn't decide whether FSN 1 is late or lost. It reports what it has, and h1 draws the conclusion. Within a flow the
conclusion is easy. A flow's packets keep their order, so a packet that's been overtaken is lost. TCP waits for three
duplicate acknowledgments before it calls a hole a loss, because the network can reorder its packets. Here one packet
behind the hole is enough.

### A hole is repaired once

h1 looks up FSN 1 in its record for flow 0 and finds W0's POSN 2. It resends that packet on the same flow, under the
same FSN. Keeping the FSN matters. If the original turns up late after all, h8 recognizes the second copy by its number
and doesn't write it twice. A bit in the header, the retransmission bit, says that the packet is a resend.

The same hole shows in every acknowledgment until the resent packet arrives. h1 must not send another copy each time. So
its record keeps track of the holes that it has already resent.

### What the loss costs the window

A loss takes λ off the window and off the flow's share, one packet by default. Say the window was 12, with 5 on flow 0
and 7 on flow 1. The window goes to 11 and flow 0's share to 4, while flow 1's share stays at 7.

The flow doesn't stop while the hole is open. Its allowance is its share minus what it has in flight. FSN 2, 3 and 4
come after the hole, but they aren't in flight, because h8 has acknowledged them. h1 counts them as released and adds
them back.

$$
\hspace{2cm} \text{allowance} = \text{share} + \text{released} - (\text{next to send} - \text{first unacknowledged})
$$

Next to send is the FSN that the next new packet takes, and first unacknowledged is the lowest FSN not yet acknowledged.
On flow 0 the next to send is 5 and the first unacknowledged is 1, so four numbers are in use. Three of them are
released. The allowance is 4 + 3 − 4 = 3, so three new packets can go while FSN 1 is still open.

{: .center}
![Flow 0's record with a hole](/images/post36/fig37.png "Four numbers are in use, three of them have left the network, so one packet is in flight")

When the resent packet arrives, h8's acknowledgment says CumulativeFSN 4. W0 is delivered, the delivered prefix covers
all three messages, and h8 notifies its application.

An acknowledgment is about packets on one flow. It can't say that a message is whole, because the message's other
packets travel on other flows. The delivered prefix says that.

### When nothing arrives behind the lost packet

A hole shows only when a later packet arrives. If the last packet of a burst is lost, nothing arrives after it. The same
is true when a whole burst is lost, or when the acknowledgments are lost. Only a timer can catch these cases. So each
flow has one, and every packet sent on the flow restarts it.

$$
\hspace{1cm} \text{timer} = \min\Big(\text{upper},\ \ \max\big(\text{lower},\ \ \text{round trip} + 4 \times \text{deviation} + \rho,\ \ \text{last sample}\big)\Big)
$$

The core is the one in TCP's timer: a smoothed estimate of the round trip, plus four deviations. The deviation is how
far the samples stray from the estimate. Four of them are added so that the timer widens when the round trips vary. ρ is
a margin for the time a packet spends inside the NIC, and the last sample is the most recent round trip measured. Lower
and upper are settings.

The value is a compromise. If the timer is too short, h1 resends packets that were about to be acknowledged, and adds
load exactly when the route is slow. If it's too long, every lost last packet waits that long before it's resent.

The two cases differ in who notices, and in how long it takes.

| | a hole with packets behind it | the last packet is lost |
|---|---|---|
| who notices | h8, in its next acknowledgment | only h1's timer |
| when the loss is known | one round trip after the next packet was sent | when the timer runs out |
| when the repair is confirmed | one round trip later | one round trip later |

When the timer runs out, h1 resends from the first unacknowledged packet. How many packets it resends at once is a
setting, and the window doesn't hold these resends back. A sender with nothing more to send can also resend its last
packet early. It does so after more than a round trip of silence, before the timer runs out.

**A fabric that reorders.** All of this assumes that the fabric keeps a flow's packets in order. Some switches spray one
flow's packets across routes, and there a 0 in the bit vector can mean late and not lost. Every implementation has to
offer two settings for such a fabric. In one, h1 acts on a hole only once it's a set fraction of the flow's share behind
MaxFSN. In the other, h1 ignores holes and leaves every loss to the timer.

### Where the resend goes

After a timeout h1 knows one thing: an acknowledgment is overdue. Perhaps the packet was lost. Perhaps its
acknowledgment was lost. Or both arrived, but too slowly to beat the timer. h1 can't tell which. So the resend has to be
safe in every case, and it needs a chance of going another way.

- **Safe.** The resend keeps its FSN, so h8 recognizes a packet it already has and writes nothing twice.
- **Another way.** h1 gives the flow a new hash value before it resends. h8 normally copies the data packet's hash value
  into its acknowledgment, so the way back is hashed again too. A NIC can be set to resend on the old value a few times
  first.

Say the link from spine B toward h8 is dropping packets, and the switches still use it. Flow 0's hash value sends its
packets through spine B.

{: .center}
![Where the resend goes](/images/post36/fig38.png "A timeout gives the flow a new hash value, and after a later one the sender can move to another pair of ports")

**First try: silence.** The SEND, flow 0's FSN 4, is dropped on that link. h8 never sees it, so no acknowledgment comes
back, and h1's timer runs out.

**After a timeout: a new hash value.** h1 gives flow 0 a new hash value and resends FSN 4. The fabric hashes the new
value, and in the figure it picks spine C. The resend reaches h8, and its acknowledgment comes back.

h1 didn't choose spine C, and it doesn't know that spine B was the problem. It only changed the value. With three
spines, the hash picks spine B again about one time in three. Then the resend is dropped too, and the next timeout
changes the value again.

h1 does the same when the SEND arrived and only its acknowledgment was lost, because it can't tell the two cases apart.
h8 then gets FSN 4 a second time, discards the copy and acknowledges again.

**After a later timeout: another pair of ports.** A new hash value changes the spine. It can't change the link from h1's
port to its leaf, or the link from h8's leaf to h8's port. So after a second or later timeout, a NIC with several ports
can move the flow to another pair of ports. The flow and the FSN stay the same.

- **Planes.** Each port is wired to its own copy of the fabric, called a plane. h1's second port reaches only h8's
  second port, so the flow leaves the first plane altogether.
- **One fabric.** Each of h1's ports can reach several of h8's ports. h1 can change its own port, h8's port, or both.

**Without waiting for the timer.** h1 learns of two failures sooner.

- **h1's own link goes down.** h1 moves the flows on that port before their next packet.
- **One of h8's ports goes down.** h8 can list its working ports in its acknowledgments. h1 believes "down" at once. It
  believes "up" only after a set time since the last "down", because a report can arrive late. The specification
  suggests 5 ms.

**A mark doesn't move a flow.** The one exception is a flow that's still marked when its share is almost nothing, and h1
can give it a new hash value. That doesn't help at h8's own port, because every route to that port ends there.

Falcon's answer to a failed route is the same kind: a new label for the flow. MRC sets the hash value aside and probes
it.

### Refused is not lost

The last case is the SEND that arrives when h8's application has posted no receive. RDMA calls this receiver not ready,
or RNR. The packet wasn't lost and nothing is wrong with the route. h8 says so itself: its acknowledgment carries a
second bit vector that names the packets it refused.

Suppose h8 refuses the SEND, flow 0's FSN 4. h1 cuts nothing, because no packet was lost and none was marked. It retires
FSN 4, and holds back the later messages that consume a receive. Then it waits for a back-off timer, or for h8 to say
that a receive is now posted. After that it sends the SEND again as a new packet, under FSN 5.

{: .center}
![A resend after a loss, and after a refusal](/images/post36/fig39.png "A lost packet is resent under the same FSN. A refused packet's data is normally resent under a fresh one")

Why a fresh FSN here, and the same FSN after a loss? A lost packet can still turn up, so h8 has to recognize a repeat. A
refused packet was seen and rejected, so nothing is left to recognize.

Falcon refuses too, with a wait time, and then resends the same packet. MRC has no refusal, and the connection fails.

### How Falcon and MRC tell late from lost

All three receivers report the same kind of thing: a number up to which everything has arrived, and one bit for each
packet beyond it. MetaRoCE calls those bits a bit vector, and Falcon and MRC call them a bitmap. So every sender sees
which packets are missing. But missing isn't yet lost. What a 0 means depends on which packets the transport numbers in
one sequence.

{: .center}
![Late or lost](/images/post36/fig47.png "Within a MetaRoCE flow a hole is a loss. Among sprayed packets it is not, unless the switch trims")

**MetaRoCE numbers each flow's packets.** A flow's packets arrive in order, so a 0 with a 1 after it is a loss. One
packet behind the hole is enough.

**Falcon numbers all of a connection's packets.** The number is the packet sequence number, the PSN, and the bitmap
mixes the flows. But Falcon keeps a few flows on fixed routes, and its sender remembers which flow carried each packet.
So the sender sorts the bitmap by flow, and judges a hole within its flow.

A Falcon system runs one of two rules for that. By the first, a later packet of the same flow has arrived far enough
ahead. By the second, the packet is still missing after a time that follows the measured round trip. The resend stays on
the same flow.

**MRC numbers the connection's packets too, and picks a route for each one.** Its packets arrive out of order all the
time, so a 0 with 1s after it is normal. The bitmap alone can't say that a packet is lost, and MRC needs other evidence.
The fastest comes from a switch that trims. The header still arrives, so the receiver knows that the data is gone and
can report it at once.

Without a trim, the Ultra Ethernet simulator leaves a dropped packet to the timer. A run can turn on two more kinds of
evidence: a count of the packets that arrived beyond the hole, and a probe. The resend gets whichever hash value comes
next. MRC can use trimming, and MetaRoCE chose not to depend on it.

Each transport charges a loss to the window by its own rule. MetaRoCE takes one packet off for each lost packet. Swift
cuts the flow's window by its largest factor, at most once per round trip. NSCC takes off the bytes of a trimmed or
timed-out packet, or resets the window by Quick Adapt.

### What each receiver reports back

An acknowledgment has two jobs. It says what arrived, so that the sender knows what to resend. And it carries the
congestion feedback, so that the sender knows how much to send next. RoCEv2's acknowledgment does little of the first
job and none of the second.

{: .center}
![What each receiver sends back](/images/post36/fig54.png "What arrived, the congestion feedback, and what travels as a packet of its own")

**What arrived.** RoCEv2 reports one number, and everything up to it has arrived. For a packet out of order, its
receiver sends a negative acknowledgment, a NAK, and the sender goes back as in the overview's go-back-N. The other
three add the bitmap, so the sender resends the holes and nothing else. MRC's bitmap has 64 bits, and its sprayed
packets spread over far more numbers. So each acknowledgment says where its 64 bits begin.

**The congestion feedback.** RoCEv2's acknowledgment carries none. Its feedback is the notification from earlier, which
travels as a packet of its own, the Congestion Notification Packet or CNP. The other three put the feedback into the
acknowledgment, so it arrives as often as acknowledgments do.

Each acknowledgment carries what its sender's rule reads. MetaRoCE's rule reads marks, so its acknowledgment counts
them, and adds the target rate. Falcon's rule reads delay, so its acknowledgment carries timestamps, and the level of
the receiver's buffers. MRC's rule reads both, and its acknowledgment also counts the bytes received, which Quick Adapt
uses.

**When it's sent.** MetaRoCE's receiver reports a hole on the first packet that arrives out of order. Falcon's receiver
waits on a short timer, usually microseconds, unless a packet asks for an acknowledgment. MRC's receiver doesn't
acknowledge for an out-of-order packet, because most of its packets are out of order. In the simulator it acknowledges
every four packets, and at once for a marked packet.

A refusal held back one thing more: every later message on the connection that consumes a receive. Tags are the way
around that. They give a connection several independent streams, so that one can wait while the others go on.

## Independent Streams on One Connection

Each NIC reports completions in the order the messages were posted. So one late packet, or one receive that isn't
posted, holds back every message behind it. That's right when the later messages depend on the earlier ones, as the
parts of one block do. Often they don't. A training job runs several exchanges between the same two hosts at once, and
they don't depend on each other.

TCP has the same problem, called head-of-line blocking. HTTP/2 puts many requests on one TCP connection, and one lost
packet holds them all back. QUIC, under HTTP/3, gives each request a stream of its own and keeps one congestion window
for the connection. MetaRoCE does the same for RDMA messages, and calls each stream a tag.

### One stream waits while another is ready

h1 posts two messages back to back, A and B, of four packets each. A is part of the block. B is a small message from
another step of the job, and nothing in it depends on A. A's last packet is lost, and its resend arrives 10 packet times
late.

{: .center}
![One message waits for another](/images/post36/fig57.png "On A's tag, B's completion waits for A's. On a tag of its own it does not")

B doesn't depend on A, and its completion still waits six packet times for A's packet. On a tag of its own, h1 reports B
as soon as B's last acknowledgment is back. The order inside a tag stays. More of the block, posted behind A on A's tag,
still waits for A.

A second connection for B gives the same result, at a higher cost. It has its own window, its own flows and timers, and
it learns the network alone. A tag costs one field in each packet and one more set of counts.

### What a tag has of its own

{: .center}
![What a tag has of its own](/images/post36/fig40.png "Each tag has its own messages, counts and order. The flows, the window and the round trips belong to the connection")

What orders the messages belongs to the tag. What deals with the network belongs to the connection.

So the fabric can't tell how many tags a connection has. A connection with several tags uses the same flows, the same
hash values and the same window as a connection with one.

Tags don't divide the bandwidth either. A congested route slows every tag's packets on that flow. A cut to the window
applies to all the tags, and the cap limits the connection as a whole.

The refusal from the last section now holds back one tag's messages and no other's.

Tags are created at both ends when the connection is set up. Tag 0 always exists, and everything before this section was
tag 0.

### Tags and flows are independent

A packet's flow decides which route it takes. Its tag decides which completions wait for it. The two are independent.
Each tag's packets go out on all of the connection's flows, and each flow carries packets of every tag.

Take A's lost packet again. Its flow found the hole and resent the packet, as in the last section. A flow numbers its
packets by FSN, whatever tag they belong to. The tag decided only whose completion waited.

An acknowledgment reports one flow's packets, and carries the delivered prefix of one tag.

### Independent streams in Falcon and MRC

Neither Falcon nor MRC has streams inside a connection.

**Falcon orders a whole connection, or none of it.** Its unordered mode reports each message as soon as it's whole, and
the mode covers every message on the connection. So no group of messages keeps an order of its own. With tags, each
stream keeps its own.

**MRC has less to order.** It carries only WRITEs, and a plain WRITE reports nothing at the receiver. A WRITE with
immediate does. Those reports come in order across the whole connection. Each one waits until the data of every earlier
request is in memory, plain WRITEs included.

**MRC shares the other way around.** Several of its connections to one destination can use one congestion controller, so
they share what was learned about the network. MetaRoCE puts several streams into one connection instead. Both avoid the
same waste, which is many windows that each learn the network alone.

## Three Choices That Separate the Transports

Each section on MetaRoCE ended with Falcon's and MRC's answers beside its own. Three choices explain most of the
differences.

The first is what is spread over the routes. With a few flows a hole means a loss, and spraying every packet reacts
faster and gives that up. The second is where the window is: one for each flow in Falcon, and one for the connection in
MetaRoCE and MRC. The third is who answers an incast. It's the receiver in MetaRoCE and in Ultra Ethernet's credit, the
sender in Falcon and MRC, and the pause in DCQCN.

Every transport here senses a queue somewhere and reacts to it. They differ in where the queue is sensed and in what the
sender limits. They also differ in how many routes a connection uses, and in what they add for an incast. MetaRoCE's
answers are marks and losses, one window divided across a few flows, and for an incast a rate stated by the receiver.

## References

- [Meta-RoCE Protocol for AI Accelerators, version 1.0](https://github.com/facebookincubator/metaroce)
- [OCP Multipath Reliable Connection, specification 1.0](https://github.com/opencomputeproject/OCP-Multipath-Reliable-Connection)
- [The Multipath Reliable Connection (MRC) Transport, arXiv:2606.18170](https://arxiv.org/abs/2606.18170)
- [Notes on Network Signal Congestion Control](https://dipsingh.github.io/NSCC-Deep-Dive/)
- [uet-htsim, the Ultra Ethernet simulator](https://github.com/ultraethernet/uet-htsim)
- [Ultra Ethernet's Design Principles and Architectural Innovations, arXiv:2508.08906](https://arxiv.org/abs/2508.08906)
- [Swift: Delay is Simple and Effective for Congestion Control in the Datacenter](https://dl.acm.org/doi/10.1145/3387514.3406591)
- Falcon Transport Protocol, OCP specification, version 1.2.0
- RDMA over Falcon Transport, OCP specification, revision 1.0
- [Falcon: A Reliable and Low Latency Hardware Transport, Netdev 0x18 slides](https://netdevconf.org/0x18/docs/netdev-0x18-paper43-talk-slides/Introduction%20to%20Falcon%20Reliable%20Transport.pdf)
- [CSIG: Congestion Signaling for Datacenter Transports](https://doi.org/10.1145/3789240.3829179)
- [Coupled Congestion Control for Multipath Transport Protocols, RFC 6356](https://www.rfc-editor.org/rfc/rfc6356.html)
- [TCP CUBIC for Fast and Long-Distance Networks, RFC 9438](https://www.rfc-editor.org/rfc/rfc9438.html)
- [DCTCP Data Center TCP, RFC 8257](https://datatracker.ietf.org/doc/html/rfc8257)
- [Congestion Control for Large-Scale RDMA Deployments](https://conferences.sigcomm.org/sigcomm/2015/pdf/papers/p523.pdf)
- [Bolt: Sub-RTT Congestion Control for Ultra-Low Latency](https://www.usenix.org/conference/nsdi23/presentation/arslan) 
