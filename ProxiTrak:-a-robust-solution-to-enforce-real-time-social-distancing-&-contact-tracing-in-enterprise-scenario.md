# **ProxiTrak: a robust solution to enforce real-time social distancing & contact tracing in enterprise scenario**

Reference
---------

> Vivek Chandel, Snehasis Banerjee, and Avik Ghose. 2020. ProxiTrak: a
> robust solution to enforce real-time social distancing &amp; contact
> tracing in enterprise scenario. In Adjunct Proceedings of the 2020 ACM
> International Joint Conference on Pervasive and Ubiquitous Computing
> and Proceedings of the 2020 ACM International Symposium on Wearable
> Computers (UbiComp-ISWC '20), Association for Computing Machinery, New
> York, NY, USA, 503--511. DOI:https://doi.org/10.1145/3410530.3414599

Short Summary:
--------------

> This paper proposes an improved distance estimation model taking in
> BLE packets over a given time window and using this to estimate
> distance more precisely. This alone would provide better distance
> estimation, but they also propose a machine learning classifier to
> incorporate both RSSI and the temporal data from BLE packets to
> further increase this accuracy. It tests a few classifiers and finds
> the RF classifier to work the best with the model they designed with
> levels of accuracy above 90% in home, office, and mixed environment
> datasets.
>
> Currently the machine learning model is device dependent. However, it
> only takes 2 minutes worth of exposed data capture to reach an average
> balanced accuracy of 84% allowing new phones to be added to the model
> quickly. They stated a device agnostic model as a further work goal.

Why did I read this paper? 
--------------------------

> This paper takes an additional approach for contact tracing. Instead
> of just tracing it alerts users if they are too close in an attempt to
> prevent COVID transmission in the first place. This is a very
> interesting approach to me and very relevant to my level 4 project.

Personal view of the paper: 
---------------------------

> I think this paper is very good overall. It has many explanatory
> graphs, and figures that show results in an easy to understand way. It
> presents two new ideas in a straightforward way, but still gives
> enough detail to be somewhat transparent. The main downside I see in
> the paper is the generalisation of the algorithmic detail. The paper
> has a very good evaluation with a large amount of data points, and
> also tests conducted on different devices and two different areas,
> which may interfere with the RSSI signal.

What problem does this paper address? 
-------------------------------------

> This paper addresses two problems. First is the lack of active alerts
> in daily life. The second is the accuracy of existing RSSI models.

Is it an important problem? 
---------------------------

> These are both important problems. Addressing these problems may lead
> to ways to further dampen COVID transmission rates.

What is the significance of the result and its solution? 
--------------------------------------------------------

> The results of this paper could pave the way for a new era of contact
> tracing apps that could reduce COVID cases further.

What are the claimed novel contributions of the paper? 
------------------------------------------------------

> It gives two main contributions. The first being a framework to allow
> for real-time social distancing (within an organisation scenario). The
> second, which is what allows for the first, is a new approach to
> distance estimation by using a combination of RSSI and "temporal"
> features of BLE packets.

What previous work is the basis for this research? 
--------------------------------------------------

> There are numerous cited prior works. RSSI has been used for indoor
> localisation such as an ICIT 2015 paper on BLE localisation using RSSI
> measurements or IPIN 2016 paper on end-to-end indoor localisation
> using phones and BLE beacons. More relevant perhaps are the
> context-aware distance solutions like face-to-face estimation using
> Bluetooth on smartphones which use the path loss attenuation model
> which this paper aims to improve upon,

What methodology has been used? 
-------------------------------

> The method was to first design and build an the app which incorporated
> their machine learning model and was capable of capturing the data
> packets to feed the network. For evaluation they used 13 smartphones
> and two locations: 5 in home, 8 in office. These were all unique
> devices. In total they collected 20679 RSSU data points. From this
> they ran multiple evaluations, such as how different classifiers
> performed and how their model compared to looking at the components
> individually.

Does the methodology seem appropriate for this problem? 
-------------------------------------------------------

> Yes, this method seems like the perfect way to evaluate this system,
> it looked at many different aspects of the system and provided much to
> draw conclusions from and use to back up their claims.

What conclusions are drawn from the results? 
--------------------------------------------

> It concludes that RF is a better classifier for this model than CART
> or KNN, further for the classifiers it also shows that RF is far
> better at incorporating the temporal aspect of the data by going from
> 2.9% better than CART to 10% better when using RSSI + temporal.
>
> It also shows that the combination of RSSI and temporal data provides
> a better accuracy in all models. What may be surprising is that just
> using the temporal data points beat using just the RSSI values in CART
> and RF and was about equal in KNN.

Are they valid? 
---------------

> These results seem valid, they have a large sample size of data points
> captured and a number of unique devices and locations that they have
> pulled from so the results would be statistically significant.

What did I learn? 
-----------------

> I learned about the application of machine learning algorithms in
> social distancing technology. Especially interesting was the inclusion
> of temporal data -- this wasn't even an angle I had considered for my
> level 4 project.

What (if anything) would I have done differently?
-------------------------------------------------

> In terms of the evaluation I think there is very little to improve on.
> Maybe they could have tried an outdoors location to calibrate their
> machine learning model for that and see how it differed from their
> indoor testing.