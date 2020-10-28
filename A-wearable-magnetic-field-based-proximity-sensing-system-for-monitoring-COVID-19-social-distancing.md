# **A wearable magnetic field based proximity sensing system for monitoring COVID-19 social distancing**

## Reference:

Sizhen Bian, Bo Zhou, Hymalai Bello, and Paul Lukowicz. 2020. A wearable
magnetic field based proximity sensing system for monitoring COVID-19
social distancing. In Proceedings of the 2020 International Symposium on
Wearable Computers (ISWC '20), Association for Computing Machinery, New
York, NY, USA, 22--26. DOI:https://doi.org/10.1145/3410531.3414313

## Short Summary:

This paper proposes a method of using localised magnetic fields worn on
the body to provide more accurate distancing readings than BLE RSSI.
Their approach uses a small magnetic field around the user as their
"social distancing zone". Fluctuations in this field allow for highly
accurate readings, and refraction and reflection do not occur as this is
a closed-loop field not a wave.

They performed a number of evaluations, most significant of which is
proving the robustness of the system. They tested the signal strength
with nothing between two nodes, and six everyday objects between them.
The results \[Figure 8\] showed that the signal strength with not
affected by these obstacles. They also performed a few real-life
evaluations and compared against Bluetooth RSSI readings. They found
that their system produced far clearer distance estimations than the
RSSI signals.

## Why did I read this paper?

This paper looked at a very different approach to distance estimation
than I will be. This is good to use as a compare and contrast in the
background for my dissertation to show examples of what my system won't
be doing.

## Personal view of the paper:

This paper provides the starting point for a every interesting concept.
However, it doesn't say anything about any privacy or ethical issues
with using a system such as this, and the evaluations results could
definitely be explained much better.

## What problem does this paper address?

Existing proximity estimation technology don't provide adequate
measurements.

## Is it an important problem?

Yes, solving this problem could open the way for much better contact
tracing applications.

## What is the significance of the result and its solution?

The wearable magnetic system is detectable to beyond a 2m distance and
is also resistant to interference from non-ferrous objects. This is a
vast improvement from RSSI

## What are the claimed novel contributions of the paper?

Localised magnetic field proximity detection on moving targets

## What previous work is the basis for this research?

\[9, 10\] Two main papers form the basis for this research. Magnetic
field-based positioning systems \[9\] and Resonant magnetic coupling
indoor localization system \[10\] both involve magnetic field-based
systems.

## What methodology has been used?

First, they designed and developed the wearable devices to create and
detect the magnetic fields. Then they run multiple types of evaluations,
some real-world and some lab based to try and get useful and
representative data. They created visualisations from this experimental
data and then used this to compare and contrast with BLE RSSI signals.

## Does the methodology seem appropriate for this problem?

Yes, they considered many factors in their evaluation of a new system
and made the direct comparison with the most used type of contract
tracing technology.

## What conclusions are drawn from the results?

This new system could track social distancing in real-time with greater
reliability and accuracy than Bluetooth RSSI signals. The system could
reliably detect encounters at 2 metres, with the field not extending
much further than this so it stays local to the user. It is also
resistant to effects from nonferrous objects between two users.

## Are they valid?

These all seem like valid conclusions; they obtained the Bluetooth RSSI
signals in the same experiment they did with the real-world magnetic
field estimations.

## What did I learn?

There are novel upcoming systems that have better reliability and
accuracy than BLE RSSI, which is the tech I'm using in my project.

## What (if anything) would I have done differently?

Created some better visualisations or explained them in greater detail,
I especially struggled to understand Figures 11 through 12.
