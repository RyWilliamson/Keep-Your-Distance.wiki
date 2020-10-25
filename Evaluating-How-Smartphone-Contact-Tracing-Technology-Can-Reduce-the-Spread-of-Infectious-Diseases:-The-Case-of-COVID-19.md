# **Evaluating How Smartphone Contact Tracing Technology Can Reduce the Spread of Infectious Diseases: The Case of COVID-19**

Reference
---------

> Enrique Hernández-Orallo, Pietro Manzoni, Carlos Tavares Calafate, and
> Juan-Carlos Cano. 2020. Evaluating How Smartphone Contact Tracing
> Technology Can Reduce the Spread of Infectious Diseases: The Case of
> COVID-19. IEEE Access 8, (2020), 99083--99097.
> DOI:https://doi.org/10.1109/ACCESS.2020.2998042

Short Summary:
--------------

> This paper provided a very in-depth look into using mathematical
> modelling to evaluate contact-tracing methods given different
> parameters. The built on previous work and developed a stochastic
> model and a deterministic model built from the stochastic model. They
> evaluate parameters such as virus reproductive rates, quarantine
> numbers, contract tracing time, recovered people and more. They used
> an SIR model -- that is susceptible (people who can be infected),
> infected (people who can transmit the virus) and recovered (people who
> are now immune).
>
> The paper also looked into different technologies used for proximity
> detection and evaluated their precision, they then used this data in
> later evaluations to show that a high level of precision results in
> fewer quarantined individuals (a lower economic impact). The order of
> precision from lowest to highest was mobile networks, Wi-fi, GPS,
> Bluetooth.

Why did I read this paper? 
--------------------------

> The other papers considered looked at evaluation based on how accurate
> and usable the technologies discussed were. This paper instead looks
> at it from an empirical perspective by creating a mathematical model.

Personal view of the paper: 
---------------------------

> I thought this paper was excellent from start to finish. They provided
> a really broad range of evaluations using their models and also showed
> how accurate their models were under a number of different scenarios
> by comparing it to real world collected data. They explained all of
> the concept they used clearly and provided many figures to aid in
> understanding the models and the evaluation results. I also really
> liked that even though they were discussing models they kept linking
> it back to real strategies.

What problem does this paper address? 
-------------------------------------

> It aims to provide a better understanding of potential use cases and
> pitfalls in contact tracing technology -- specifically how they impact
> the control and spread of the disease.

Is it an important problem? 
---------------------------

> Yes, a better understanding of how the diseases spreads and can be
> controlled given a different range of parameters can help shape the
> approach we take to a second wave.

What is the significance of the result and its solution? 
--------------------------------------------------------

> The generation of their continuous model allows for evaluating the
> epidemic and how different quarantine methods in large populations
> will affect cases.

What are the claimed novel contributions of the paper? 
------------------------------------------------------

> New stochastic and deterministic models that can be used to predict
> and evaluate contact tracing and quarantining methods. These models
> are improved from prior works as they take quarantined people into
> account.

What previous work is the basis for this research? 
--------------------------------------------------

> They used a method proposed in Epidemic contact tracing via
> communication traces \[28\] to estimate how noisy the different
> contact tracing methods (Bluetooth etc.) were vs the "real data". They
> looked at papers like Contact tracing in stochastic and deterministic
> models \[26\] for stochastic models reduced to a deterministic model
> with different parameters sets. This was the methodology they built
> their models from.

What methodology has been used? 
-------------------------------

> There were many experiments ran during this paper, mostly based off of
> the stochastic and deterministic models created. First the two models
> themselves were evaluated specifically their precision and how
> applicable they were. They did this using real world data to compare
> the models against each other. Then, using their models they went onto
> evaluate the efficiency of various quarantine measures and tracing
> technologies.

Does the methodology seem appropriate for this problem? 
-------------------------------------------------------

> Yes, this methodology provides in-depth evaluations on the issues
> presented in the problem.

What conclusions are drawn from the results? 
--------------------------------------------

> There were a number of conclusions drawn from the evaluations. First
> the contact tracing technology itself needs to be both fast and
> precise when detecting contacts. Also, the tracing technology used
> should be accurate which allows for greater selectivity when it comes
> to quarantining people. The final conclusion is that if a second wave
> occurs, due to some of the population being immune, using mobile
> contact tracing becomes much more feasible.

Are they valid? 
---------------

> Yes. Evaluations were very thorough, considering many possible issues
> and addressing them in in paper.

What did I learn? 
-----------------

> I learned a lot about how contact tracing technology couldn't have
> been effective in stopping COVID transmission. However, it can be
> effective in a second wave scenario as some percentage of the
> population will already have immunity.

What (if anything) would I have done differently? 
-------------------------------------------------

> Only thing I would consider changing is Figure 3 as it is quite
> overwhelming to view at first given just how much data is presented on
> it. Maybe not replace these but supplement them with separate
> diagrams.