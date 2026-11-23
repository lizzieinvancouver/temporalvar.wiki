## 23 November 2026
* Seedbank half life as emergent property of overwinter survival (kept constant) and germination rate: what is the seedbank half life of each species?
* ...so we get the intersection of environment and germination as determining seedbank half-life

We can plot and calculate seed half life! Calculate:(seeds this year * germination rate)... with a dash of survival on seeds this year -- one way the benefits of exotic life history can become detriment (but then we have to check the exotic can persist in wet environment).

Then we discussed my (Lizzie) struggles with writing this and agreed that maybe I should track down data showing high germination rate of exotics vs natives... and just write up how this COULD become a disadvantage in a shifted climate (and we're moving into a time when the ability of the natives to have longer seedbanks is more important) .... Megan thinks this would be a hot piece if we write it up quick for the mega El Niño. 

... or some examples! Megan has an algal example from Kaneohoe Bay (wee phase shift). Or a Stephen Jackson example ... but that is too long a timescale. 

Megan found a cheatgrass example from Claude and a California one.... she will read the abstracts if they are real papers. 

## 22 October 2026
Looking at issue #74...making sense of cool new plots!
* Top right (case 1 end of wet): Why does exotic do worse with more tracking? We don't know ... we should find out! Does it germinate too much and get hammered. 
* Middle left (case 2, end of dry) -- coexistence goes away with high tracking: When they are both tracking very well there is little effect of seed bank, it is mediated based on competition
* So the best case for the native is case 1: where it goes rarely but in those years, most of it goes. From wet to dry it seems to move into its ideal climate...? (We want it to be worse for both.) 

How often does $\tau_i$ overlap with $\tau_p$? Well, $\tau_p$ is independent of $R_0$ ... so, there you go. But does it matter where the $\tau_i$ is relative to $\tau_p$.

Three similar outcomes with three different life-histories... but maybe we need to confirm the loss of coexistence is due to exotic burning out seedbank. Maybe check germination rate vs biomass produced (aka new seeds at end of season)? May also want to look at per germinant success! (And total seedbank? And/or percentage of seedbank germinating...) Is the native doing way better or just holding while the exotic declines? Let's find out!

Could also look at full range of alpha.

## 10 September 2026
Victor, Lizzie and Megan and reviewed issue [71](https://github.com/lizzieinvancouver/temporalvar/issues/71) and discussed how to frame the paper. Some notes...

* Megan asks: Is tracking the really important (she then talked herself into this: yes, it expands environments under which high germination occurs) 
* ... but then tracking terminology is not helpful
* should we replace alpha with mean germination? 
* rename alpha: germination plasticity? Germinates under a wider range of climates (maybe?) 
* seedbank survival is not germinating (good survivors are poor germinators) and overwintering (another component)

### Paper angle:
* germination and survival (inversely related)
* invasive species are successful because they germinate under a wide range of conditions. Are there conditions under which that strategy becomes a detriment to its success with climate change? 
	- extended periods where high germination leads to germination failure (seedbank failure) which is either persistent drought or long-mean shifts?
	- colors of noise?

### Next up ... 
* Frame the paper! Then work on the plots.
* Lizzie will draft an abstract and outline some points.  

## 24 August 2026
Lizzie and Megan met and reviewed issue [71](https://github.com/lizzieinvancouver/temporalvar/issues/71)... 

Megan does not see exotic as flirting with extinction (in [first example](https://github.com/lizzieinvancouver/temporalvar/issues/71#issuecomment-5372641366)), she thinks it would have a been fine if we kept conditions the same (it is a case where native has an advantage and will stay at a higher abundance). 

Megan loves the one here: https://github.com/lizzieinvancouver/temporalvar/issues/71#issuecomment-5392740183

So! Natives have a competitive advantage; exotics succeed because they track the environment and germinate well, but that can become a liability during a significant drought period, because they can burn themselves out. 

<img width="520" height="399" alt="meetwithmegan1" src="https://github.com/user-attachments/assets/4c0111b6-df39-40f1-957a-0931c5b484af" />

Above: Top circle makes sense, the exotic wins via its germination advantage, but what happens in the bottom right? They're identical (equalizing mechanism) ... NEXT screenshot 

<img width="520" height="399" alt="meetwithmegan2" src="https://github.com/user-attachments/assets/d5baa744-6e93-4cef-a0c0-e1354f4b6df7" />

... but I forget what we said here....

Can we have [these plots](https://github.com/lizzieinvancouver/temporalvar/issues/71#issuecomment-5259331889) for end of first wet period? I think they are similar to above, but updated with new fixed gmax?

How to pitch (to discuss more next time!)
* Super bloom in California commentary, go on a walk with us! 
* Or, we make it a research article and focus on the climate simulations as our angle so 'don't look too closely at the model!'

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