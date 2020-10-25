# **Technical Perspectives of Contact-Tracing Applications on Wearables for COVID-19 Control**

Reference
---------

> Viktoriia Shubina, Aleksandr Ometov, and Elena Simona Lohan. 2020.
> Technical Perspectives of Contact-Tracing Applications on Wearables
> for COVID-19 Control. In 2020 12th International Congress on Ultra
> Modern Telecommunications and Control Systems and Workshops (ICUMT),
> 229--235. DOI:https://doi.org/10.1109/ICUMT51630.2020.9222246

Short Summary:
--------------

> This paper covers the technical details of the wireless contact
> tracing solutions in use. It also somewhat considers wearable devices
> and the technical challenges that come in designing these solutions
> for use on them. It states that contact tracing solutions currently
> only consider other users using the same technology / app, but it does
> mention other approaches exist albeit used in other contexts. False
> positives and false negatives are discussed with their effects on user
> adoption or risk to users considered, along with how BLE RSSI and also
> time-based errors can cause this.
>
> It notes that wearables rely on BLE for communication between other
> wearables and mobile devices. It also briefly discusses the use of
> other long range and low power technologies that are being
> incorporated into wearables such as LoRa to further conserve battery
> but are not currently being applied to contact tracing.

Why did I read this paper? 
--------------------------

> Most of the papers on COVID 19 contact tracing focus on
> smartphone-based contact tracing. I wanted to get a look at how
> wearables were used and how they differed from smartphone based
> solutions.

Personal view of the paper: 
---------------------------

> Overall, I think the paper is decent however I feel based on its title
> and abstract that it should have discussed wearable devices more --
> which was the main reason I'd read this paper. The technical details
> are well presented with the formulas shown well described in fairly
> non-mathematical terms. It also does a good job of providing both
> sides of any given argument or technology.

What problem does this paper address? 
-------------------------------------

> Surveys that compare existing proximity detection systems are not as
> numerable as they should be. Also, the limitations of the wireless
> signal technology have still not been fully explored.

Is it an important problem? 
---------------------------

> Yes, both are important, but I feel the main contribution made is
> moving forward the exploration of the technical details of wireless
> signal technology. The more we understand about this technology --
> especially when presented in an easy to digest manner -- the better
> systems we will be able to design for contact tracing.

What is the significance of the result and its solution? 
--------------------------------------------------------

> Presentation of multiple technical strategies and their comparison in
> a technical sense allow the reader to get a good understanding of the
> current state of the technology.

What are the claimed novel contributions of the paper? 
------------------------------------------------------

> The paper does not make any new contributions but rather gathers
> existing research and presents it as a single linked write-up.

What previous work is the basis for this research? 
--------------------------------------------------

> This paper used a lot of previous work on the technological aspects of
> BLE, LoRa, WiFi, and both wearable devices and smartphones. It also
> looked at existing full solutions such as DP-3T \[7\] or approaches
> based on completely different technology like the magnetic fields in
> \[15\].

What methodology has been used? 
-------------------------------

> No practical experiments were carried out, but visualisations were
> created based different values applied to the equations the paper
> discussed. These results were then used to discuss different success
> rates for parts of the technology at different target prevention
> probabilities.

Does the methodology seem appropriate for this problem? 
-------------------------------------------------------

> The methodology was appropriate as this was a survey of existing
> technologies. However, it should be kept in mind that in the real
> world there may be influences that were not discovered in these
> visualisations.

What conclusions are drawn from the results? 
--------------------------------------------

> A completely standalone system has good portability, ease of use, and
> usually a long battery life than other types of system. Their view is
> that these standalone systems are more likely to be widely adopted but
> provide more challenges outlined in Table 1.

Are they valid? 
---------------

> Possibly. The paper gives a lot of evidence to suggest that their
> conclusions are correct, but I believe there are external
> considerations that they have not fully addresses in terms of the
> adoption rate of standalone systems. For example, they give problems
> with these systems in Table 1 but don't elaborate on how any of these
> could affect adoption rate.

What did I learn? 
-----------------

> I learned about how timing-based distance measurement systems is
> subject to Doppler error causing inaccuracies.

What (if anything) would I have done differently? 
-------------------------------------------------

> Explained what the "Doppler error" was exactly in the paper and given
> this paper a different name -- I don't feel it sufficiently discussed
> wearable devices as they are commonly thought of. Finally, some of
> their visualisations were difficult to parse, specifically figures 3
> and 4 as they were 3D plots.