## 11 August 2026
Lizzie and Megan and Victor met and reviewed issue [71](https://github.com/lizzieinvancouver/temporalvar/issues/71)... 

We spent a while wondering WHY gmax does not matter, we think we should look at the diff in germination between the simulations (and number if any of 0 germination years says Lizzie) to try to understand this better. 

We need some plots to convince us that in the special yellow area, the exotics burn out. Megan suggests we look at some runs in that area and plot remaining seedbank and germination over the time periods. 


## 17 July 2026
Lizzie and Megan met and reviewed issue [71](https://github.com/lizzieinvancouver/temporalvar/issues/71)... 

The benefit of thinking of it as a optimization problem is that you tweak parameter space to find out where there is coexistence versus exotic and native wins; but this is challenging when the environment is randomly assigned each time.

Native should be closer to tauP (tauI) but track less ... and germinate more! So varying $g_{max}$ makes sense, we also know it varies from experiments but we don't know if s varies (so keep it high and identical across species)

So basically, we have c trading off with a combo of tauI/alpha/gmax (we could call this effective germination) and we need to know how they trade-off better. 

Maybe it would be good to start this, by taking one draw of the environment and get more draws of the parameters ... actually maybe it would be good to take the SAME draw of the environment and look across the three parameters following some basics of how we say exotics and native must differ ...
- alpha: native is 0; exotic varies 0-1
- tauI: Try making it fixed and see if we can get by without it as a first pass? 
- gmax: varies 0.5 to 0.99 but the exotic gets the higher value
- c: not sure of the range ... maybe try: 15-25 (or 5 to 50?! We're really not sure) and make sure native gets the superior c (whatever that is, check for the lower R*)


Alternative musings... mostly by Lizzie that could be useful if the above idea TOTALLY fails: Try some runs drawing different environment each time and also ...
* Draw alpha, tauI and c from a distribution ... 
* Draw alpha, tauI, gmax and c from a distribution
* Maybe: Draw alpha, gmax and c (no tauI) from a distribution 

_For all of these could use a copula to make sure c trades-off with effective tauI (or effective germination) but brute force works fine probably also._