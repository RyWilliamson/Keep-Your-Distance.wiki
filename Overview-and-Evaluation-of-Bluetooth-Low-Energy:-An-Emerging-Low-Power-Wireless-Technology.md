# **Overview and Evaluation of Bluetooth Low Energy: An Emerging Low-Power Wireless Technology**

## Reference:

Carles Gomez, Joaquim Oller Bosch, and Josep Paradells. 2012. Overview
and Evaluation of Bluetooth Low Energy: An Emerging Low-Power Wireless
Technology. Sensors (Basel, Switzerland) 12, (December 2012), 11734--53.
DOI:https://doi.org/10.3390/s120911734

## Short Summary:

This paper describes and evaluates the, upcoming at the time, Bluetooth
Low Energy protocol. The protocol has two main parts; Controller
comprises and Physical and Link layers and the Host which handles upper
layer protocols like GAP, ATT etc. Figure 1b which looks at the
structure of a BLE data unit is of specific interest. There are
advertising and data channels. Advertising channels are where
connections are broadcast and scanned for, and data channels are used
after a link has been established.

They performed evaluations of the BLE protocol in terms of three
different dependent variables -- energy consumption, latency, and
piconet size. (For my dissertation piconet size is not especially
relevant.) There is a huge trade-off in energy consumption, the most
energy intensive settings (connInterval 7.5ms and connSlaveLatency of 0)
gives a battery life of 2.0 days. This compared to the largest lifetime
of 14.1 years. For my project, the numbers will probably be lower than
2.0 days from other processing and frequent advertising.

## Why did I read this paper?

To improve my understanding of the BLE stack and see some concrete
evaluations performed using BLE on attributes like battery life.

## Personal view of the paper:

This paper is good. It goes into a good level of detail for a mid-level
understanding, not getting bogged down in details but not so high level
as to limit understanding. This paper mostly focuses on evaluation of
the technology and doesn't posit many new ideas. Despite this, the
evaluations that it provides are relevant and detailed enough to use as
a basis for forming understanding of how the different parameters of the
BLE protocol effect data rates and battery life.

## What problem does this paper address?

A lack of understanding at the time of the "new" BLE protocol.

## Is it an important problem?

At the time this was an important problem, as developers needed to
understand this new protocol to be able to effectively use it.

## What is the significance of the result and its solution?

The evaluations and descriptions given allowed many people (this paper
was cited 649 at time of reading) to base future research on it.

## What are the claimed novel contributions of the paper?

Theoretical and practical evaluations of the BLE protocol in terms of
energy consumption, latency, and max piconet size, along with
explanations of each and of the BLE protocol itself.

## What previous work is the basis for this research?

The Bluetooth 4.0 specification \[1\] from the Bluetooth special
interest group was the main basis for this research.

## What methodology has been used?

First theoretical evaluations based on specification details were
performed, then practical evaluations were performed and compared with
the theoretical ones. This allowed this to see where results
significantly differed and allowed them to delve further into why this
was the case (e.g. the data rate being much lower in practice than in
theory.)

## Does the methodology seem appropriate for this problem?

Yes, performing both theoretical and practical evaluations allowed them
to show the reader that claims based on specification information may
not be feasible in practice, and gave them a more realistic view of the
state of BLE.

## What conclusions are drawn from the results?

There is a trad-off between energy consumption, latency, piconet size,
and throughput which is largely dependent on two parameters --
connInterval and connSlaveLatency. By tuning these parameters, you can
meet many requirement specifications. However, there are a number of
options that seem feasible in theory but due to practical limitations
would not work.

## Are they valid?

Yes, these conclusions are backed up by well designed evaluations.

## What did I learn?

I learned about the BLE protocol details, with more of a focus on the
data side of BLE than I'll mostly use in my project but still very
useful. Also, importantly, I learned about the BLE privacy features
allowing a device to use private addresses and change often to help
mitigate device tracking.

## What (if anything) would I have done differently?

I don't think there's anything I would have done differently for this
paper.
