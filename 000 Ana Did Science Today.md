---
up:
  - "[[001 The Bridge]]"
dg-publish: true
---
## 2026/12/21




## 2026/12/16

Removi o código que foi usado para verificar os pixels que provavelmente tem alguma perturbação de floresta.

Havia importado os dados TEMPORARY_time_since_mature_biomass para verificar a biomassa mais alta das florestas que tinham pouco historico de uso de terra.

Nota -  organização ajuda, mas também é bom tomar café/pastilhas de cafeína para trabalhar.



## 2026/12/02

Voltando ao código de mudança climática.

O que já foi feito:
- importar dados do CMIP6
- organizar alinhamento e exportação de csv
O que falta fazer:
- Mapas da asíntota nos cenários diferentes
- Usar os dados de cada cenário para fazer gráficos de projeção de cada combinação de 3 cenários de mudança de terra e 3 cenários de mudança climática

Preciso exportar o csv com:
1) as informações gerais de cada ponto
2) as projeções de terra
3) as projeções de clima

de maneira que seja fácil depois cortar e colar de um pro outro.

Potentially I will also need to export 

´

Check whether it makes sense that ESA CCI would catch biomass disturbance  (partial logging)


## 2026/12/03
Could be interesting to have a lower bound of disturbance to indicate that there is more than expected.

frontiers in forest and global change
environmental research letters
conservation letters
ecological applications
journal of applied ecology


comparisons between mapbiomas and eu tmf (including disturbed forest biomass differences)



## 2026/11/11

Planning for the next two days at home.
1) Write README for Climate Change chapter
2) Generate 9 forecasts for combinations of 3 land cover scenarios and 3 climate change scenarios
3) Update code/README for Forest Regrowth chapter
4) Update text for Forest Regrowth chapter (including references)

No field data to recover from degradation

Can we distinguish degradation from regrowth from zero? Would be cool if that explains the difference in agreement between the two products.


## 2026/10/29

huge variance of biomass
our evidence suggests biomass is not starting at zero
equivalent to 27 year time lag / headstart would be necessary for the leftover biomass

The issue is that it is systematically ==not starting at zero.== with this we estimate growth curves starting at zero
 
MapBiomas 

Get pixels that have 10 years of pastureland and see the distribution of ages

Check the histograms of the sampling after year 3

Make a histogram of number of years under pastureland

Check if that tracks for all years - 2 year olds, 3 year olds

Let's see if this makes sense. Poke at it.


we are considering the effects of mature forest biomass changes on secondary forest growth through the asymptote

think of how to incorporate negative growth rates due to the decrease in asymptote




Try out and see how a 10-year rolling average vs fitting a gam on the rainfall data before putting it into

Main figure with climate distinction as well as land cover distinction over time.

Map of current and future asymptotes (ssps 1 2 and 5)

Ask fred about the drop in asymptote changing the growth rate.



## 2026/09/24

I'm noticing how I really should organize this script. Comment things so I don't get lost. It's easy to get confused with all the different predictors, ssps, and historical info.
## 2026/09/23
Life will be organized around phd, housework, friends, family, and exercise.
Random ad-hoc tasks sprinkled in as needed (errands).
While in Montreal, try to focus in lab on mondays and tuesdays as much as possible. Can take the ride with Newaz on monday early morning if needed.
Wed, Thu, Fri, Sat in Ottawa to get phd/housework/exercise done.
Only things on the side are 2 hours per week of Farsi and RFFL, pre-scheduled from 5-6PM on weekdays.

Spent some time incorporating the pseudocode as code.

## 2026/09/22

Making figure with the changing growth rate per year.

I fit the model with the historical data to get the coefficients. Those are fit with the historical asymptote.
From these, I use the growth_rate derivative to get the growth rate year by year with the updated, changing asymptote and with the climatic conditions of each year, using the fit parameters of the historical data. This will get the growth rates of each age, with the conditions of the land when it reaches that age.
then, given the chapman-richards equation for that region, I get the conditions from year one, and from then one update dAGB/dt given the changing conditions to find what is the following year's AGB given age and climate change, since the growth conditions are no longer constant.
I will fit one set of parameters for the history, and then use them to make three trajectories, one per SSP.
Then I make two plots - one with cumulative AGB, one with growth rate per year.

for scenario in (ssp1, ssp2, ssp3):
	select the columns with that ssp for the predictors that are included (either precipitation, for the asymptote, or as predictors for k)
	starting_agb <- agb for year 2021, assuming lands are abandoned in 2020 (A(1-e^kt))
	df_agb <- data.frame(2021 = starting_agb)
	df_rates <- data.frame()
	age = 0
	for year in (2022, 2100):
		get the growth rate for that year
		age = age + 1
		predictors_year <- columns of df with the year in the name
		k = sum(coefficients * predictors) (use same code from growth_curve function)
		year_rate = Ake ⁽-k * age)
		df_rates$year = year_rate
		from that growth rate, estimate the year's agb
		year_agb = df_agb$year - 1 + growth_rate
		df_agb$year = year_agb
		
		



## 2026/09/18
Figuring out what is wrong with nssh. How could it be higher in the worst scenario?
Interesting - nssh is expected to counterintuitively increase with warming because warmer air holds more moisture. Soil moisture, however, will decrease.

![[000 Ana Did Science Today-55.png]]

However, if we correlate this with mature forest biomass, it would expect a maximum forest biomass to increase with climate change - the opposite trend than soil moisture.
This raises the question of which predictor to include - I will have precipitation for now as I expect it to be the one to actually decrease with future climate in a pattern that should match the change in biomass.

Ok now I am unsure about the meaning of the R2 here. I want the fit of the predicted secondary forest biomass given the CURRENT asymptote for sure, since the future asymptote isn't here yet. So now I'm splitting my code in two - I will get the R2 with the current asymptote and then make predictions for each scenario using the future_scenarios_area data from Bezerra et al.

Ok, got the results for 2050 - as expected, not much difference between the scenarios
![[000 Ana Did Science Today-56.png]]

So for 2050, the difference between the scenarios won't be interesting. But what would be interesting is the difference between these scenarios and the historical precipitation. checking that right now.

![[000 Ana Did Science Today-57.png]]

This is the result of the Tukey test:
                         diff        lwr         upr     p adj
ssp126-historical -26.9268552 -28.068283 -25.7854277 0.0000000
ssp246-historical  -0.1862031  -1.327631   0.9552243 0.9752356
ssp585-historical -48.7946663 -49.936094 -47.6532388 0.0000000
ssp246-ssp126      26.7406520  25.599225  27.8820795 0.0000000
ssp585-ssp126     -21.8678111 -23.009239 -20.7263837 0.0000000
ssp585-ssp246     -48.6084631 -49.749891 -47.4670357 0.0000000

so somehow the historical is not significantly different from 246. Not sure why 246 is higher than 126. need to verify that tomorrow

## 2026/09/17

good outcomes today - organized the scripts and am starting to make proper future predictions.
main problem: somehow nssh is higher under 2100 in ssp 585? there is something wrong over there. I will check other data, and see if somehow I am interpreting it incorrectly.

I am setting up a bet with myself that I will **start work at 9 AM.** Any day that I don't, I pay $5. Starting tomorrow because today it's already late but I will get there as much as I can.

Today I am taking a second to rethink my life and organize my code with the info I got from Noah this Monday. I just want to have results ASAP.
  

add water table data as additional to precipitation. how much is it related to precipitation now?

what measures of water table - depth and amount

by 2050 we are in the middle of the curve, but by 2100 it will be asymptote. by then climate change will start counting.

consider precipitation difference between today and 2050.

check savannification by 2050. the difference between 2050 and 2020 is interesting enough.

regrowth in the short term might be a very important climate mitigation factor because it grows the fastest by then

- do 2050

- check water tables

- write alternative messages


## 2026/09/11
Found the map!! https://www.nature.com/articles/s41597-023-02637-7#Sec6
JK - it founds a weird increase in cropland under SSP1 because of assuming the Brazilian government will expand the sugar cane plantations. Looking into other maps at 1km resolution.
Changed to this one from scientific data https://zenodo.org/records/4584775

To get regrowth, since it doesn't have area percentage (just forest/non forest at 1km resolution) I considered as regrowth the pixels that the same dataset did NOT consider to be forest in 2020 but considered to be forest in 2100.

It is interesting how different are these methods - one finds cropland to increase under SSP1, another one finds basically no regowth under SSP5 (Bezerra), and now this one finds at least some regrowth in all scenarios.

My main concern is whether the regrowth will be considered realistic if the current cover is at 1km resolution, so it misses out on the fine dynamics of secondary forests. Honestly though that could be the least of the concerns/limitations of this model...


## 2026/09/10
fit_asymptote - show the R² and predictors included with forward selection through polynomial, GAM and random forest with all pixels included (forest and savanna). Then show the R² with only forest pixels.

Finally, we will stick with the asymptote being random forest only with soil moisture, it seems like. So, would the only climatic factor that we care about changing be soil moisture?

I guess I can then use this asymptote to fit the regrowth model for 2022 and see which historical climatic predictors actually matter at that time.

For now, however, I will not do that. I will leave that for a second iteration of the model. I will go ahead and finish the pipeline on fit_secondary, making the future predictions of secondary forest biomass for 2100.

However, for that, I need the expected cover in each scenario. I don't really see the point of this paper right now, honestly. I guess it's a way to indicate that we must consider climate change and how it will affect carbon sequestration - for that, I can pick one scenario for land cover (say SSP1) and see how the final carbon accumulated will change depending on climate change only, controlling for area.

Need to choose the dataset for the final land cover.





## 2026/09/08
Continuous variables for soils
Could it be that the main variable really is precipitation/rainfall?
Explaining 60% is already pretty legit.

The additional predictor variables : soil gradients, phosphorus (cation exchange capacity). Do it with continuous soil.

Read the papers they sent.
What other variables 
How do we think the remainder is interacting? the remainder could just be error from GEDI.

How do we think the 40% of unexplained variation may be shifting?

Soil moisture.
Check simple elevation and slope just to see.
Check phosphorus map across the Amazon

How does CEC match phosphorus?

Residual overshoot - what other factors would affect the biomass.

Now the variation is different - see if including the environmental predictors into the growth rate would make a difference.

Check if the correlation between soil moisture, precipitation and solar radiation stays in the future.

## 2026/09/02
The transition happens below 2000 precipitation.

validate - I could fit it to some time in the past (2015) and then compare it with 2022 and see how it works.
could exclude the ones that flip back and forth because of uncertainty -  

check how much of the area would become savanna

what is the predicted overall biomass across the three scenarios (plus maps)

compare the predictions to a baseline of current mature forests

consider land cover changes under the three scenarios - see WHERE forests are regrowing. is all of that area going to be savanna?

make maps for 2100 with areas that are transitioning

see how the transitions will affect the biomass of secondary forests  

bistability/uncertainty - how large is this area where it's neither sure to be forest nor savanna? does that range change in the future? How much is expected to transition to begin with.

do those areas match the areas where we expect regrowth to happen in the only area where

  

if I consider the current mature forest as asymptote

## 2026/08/28
Having issues downloading CMIP6 data from the import_CMIP6.py script, used for the IPCC report. (https://cds.climate.copernicus.eu/datasets/projections-cmip6?tab=overview). The API code generated by the Climate Data Store also doesn't work, so it is not my fault. I am moving on without the historical data pre-2010 (that for some reason I accidentally did not download) and using 2010-2015 as my historical data reference.

Finished organizing the raster files in CMIP6_raster to add the new CMIP6 predictors to google earth engine. In the future, need to try again on copernicus to make sure I am downloading a longer historical range and including the year 2015 (that somehow got skipped here) for the proper inclusion of the predictors in historical and future data.


## 2026/08/26
Not sure why exporting one pixel per grid cell is not working. Would have been the best option. Wondering now if I should move on without it.

Exporting one mature forest cell per secondary forest cell wouldn't work well either - should just export the future climate data per secondary forest cell to make the three possible asymptotes, and train the model with the historical data (means from 1985-2014) with the mature forest. So there are two dataframes to be exported, one with historical + mature and one with future + secondary.

How to handle the three different types - forest, bistable, savanna? I will just ignore those categories for now in the training but I will have the classification as a layer in the data to identify the type of forest in the future and see.

Ok - ignored it to use it for sampling 


## 2026/08/25

Setting up my tasks per chapter and per time interval to avoid overwhelm.
Finished uploading the climate change data to google earth engine - now it's just exporting the dataframe based on that to build the model.

## 2026/07

Some pixels have formação campestre as the final class. Some misclassification. I am tending to call "savanna" everything under the cerrado biome.
![[000 Ana Did Science Today-55.png]]


look into flavia costa work vs carlos nobre turnover regrowth
how much change we will see by 2100 if there is regrowth - 
compare with bioclim - see which variables have been used a lot and are reasonable beyond the raw CMIP6 data.
get the models combined

expand from the amazon biome to the amazon basin

https://brasil.mongabay.com/2026/07/amazonia-nao-e-uma-so-e-enfrenta-processos-diferentes-diz-ecologa-do-inpa/


add media section to CV/personal websites
add talk in cop (cancelled due to fire)


I believe it can't be random forest because some of the future readings are out of the range of what is currently observed in the Brazilian Amazon.

At the same time, rf had the highest r2 estimated, so not sure what to do here.

Ok - tomorrow I would like to take some time to think over my notetaking process and my pomodoro system so I have one task per block. I can get overwhelmed with the amount of things to do and the open-ended time period. breaking down the task into time chunks is ideal

Right now I set a 25-min pomodoro timer and with this I will make the predictions with random forest and export them into a map to show, and have three maps of mature forest biomass (for the three scenarios) and ready to incorporate into the secondary forest model as a submodel for the asymptote

Unsure if the best way forward is to keep the mature climate fit as its own script and then export it,  or export the mature climate predictors as well.

Ok now in this session I will add the mature forest predictors to the secondary forest data and get the asymptote like that. Minimizes exports. I will let this current export finish though just for ease of getting results quickly.

Also, later I need to look into both CMIP6 data sources and get them both into one proper CSV (check resolutions and such).

- check proportion of savanna/forest, check sampling
- uniting CMIP6 data (TODAY)
- time budgets for everything - esa cci biomass
- what approch did flores use to find the transition/uncertainty/bistable zones (look into the literature a little bit - brian is uncertain about the bistability classification)
- make maps of savanna transition based on environmental predictors. Later think if there are feedbacks and such, that could be considered.

15% of time chapter 2, 15% of time reading for arguments for chapter 3. Think of writing slowly and it will give us time to think though these problems

- could we use a probability distribution
- landtrendr
- ccdc
- bulc-d






There are two CMIP6 sources in the Climate Data Store. First thing to do is to organize those and make sure that I am reaching to the correct value.

Exporting average historical data for mature forests and the equivalent value for 2074. Unsure if I should average the future predictors, and what would that be the consequence.

Want to later run the mature forest model to 1) fit the model for current forests with the mature forest asymptote submodel and 2) make future predictions based on that data. Could do that using a GAM or random forest, unsure whether to think of some way to make the predictions considering the gradual warming of climate, and if not whether that could make ecological sense to just consider the final asymptote (kinda makes sense that the final value is what it is)

The other thing to consider is the mature forest biomass estimate because of the yearly "noise" - I could get the average over all the years for which we have ESA CCI. Honestly I don't think much would change, but it could be interesting to compare the predictions with 2020 biomass with an average of multiple years for example.
confirmed the average is better!

this is the average:
![[000 Ana Did Science Today-53.png]]

the values before have way more satellite tracks and visible noise (pixels with extremely large or low values). these averages are more reliable


After that's done, I can look into tipping areas and transitions into savanna.




Chapter 3

==Climate Change - Include climatic predictors as a submodel for mature forest biomass, and infer how the drought will affect the biomass and regrowth rates by 2100.==

**Cons**
Hornet's nest: contentious topic
Oversimplified: May not be realistic to say that the asymptote will change directly in relation to climate
Drought frequency: How are these dynamics going to change under unprecedented droughts?

**Pros:**
Mechanicalistically simple - "SDM" with the regrowth model into it.
Interesting topic - maybe bigger paper?

**Reading:**
Could use someone else's model for future forest vs savanna cover
Regional climate forecast models for the Amazon
Asymptote climate models - how much is mature forest biomass going to change (borrow)
Land cover models/dynamic vegetation models
Fire models? (borrow)
State transitions?
Surrounding mature forest cover?
Forest persistence is actually the most important factor.

Forest area is more important than the SSP changes







==Management: We investigate the main ways in which forest regrowth models may help inform reforestation==

**Cons:**
Shakier idea:
Brazil? Panama?
We may be reinventing the wheel. Who has done this better?

**Pros:**
More interesting?

Protected areas around the Amazon (large scale) vs surrounding cover/fire (small scale)
Redeforestation
Not all land use is equally likely to be converted back to secondary forests (pasture vs soy)
large small models may not be useful at smaller scales - maybe models can't help at smaller scales













Done with the revisions. Plan the next tasks
- check on code to finish commenting
- contact jorge, jeff hall and catherine potvin on plots after 2015
- give brian the email to ask for plots from 2nd for
- check on the refund







- [ ] Reviewer 2, question 1
	- [ ] explain how the error propagation has been incorporated into the paper and the lag remains.
	- [ ] Give them the R², and make sure the code is updated. Back up old CV function and update everything to bootstrapping.
	- [ ] Run error_propagation again with old grid (without including only pixels with all the same age as neighbors)
	- [ ] redo fitting to field data with error-propagated curve
- [ ] Reviewer 2, question 2
	- [ ] explain why the sampling method without excluding edges is suspicious and could artificially lower the biomass
	- [ ] show how we did a new resample that is even more rigorous - we included only pixels that are surrounded by all pixels of the same age - and the values remained the same. Maybe part of the reason why this happened is that the secondary forest pixels are also spatially autocorrelated (usually pixels of the same age could be aggregated together - although we did not test this, since was not necessary). Keep the code for this separate.
	- [ ] explain the isolated pixels removed are the ones in very small patches, of less than 1 hectare. the only difference is that we removed the edges too.
	- [ ] explain how we also created a mask to remove the age pixels in the boundary between two esa cci biomass pixels, and the values also remained the same, so that is not the solution.
- [ ] reviewer 2, final recommendations
	- [ ] did that, explained in the previous comment.
	- [ ] considered GEDI, and it in fact had worse overall correlations with forest age.
	- [ ] mention that we introduced the figure with the spatially-specific lag

 




\hl{Though we fit the detection lag as a single average value for the entire Amazon basin, we expect the lag to vary spatially given the locally-specific trajectories supported by our model. To examine this spatial variability, we fit the model for 10,000 randomly selected regrowing pixels in each of four major ecoregions of the Amazon (in the deforestation arc, with enough secondary forest cover and diversity to fit the model)}~\ref{fig:figure_4_lag_ecoregions}. \hl{Across these regions, estimated detection lag varies from 22.6 to 40.3 years, reflecting regional differences in regrowth rates and illustrating the complexity of detecting regrowth in a diverse Amazonian landscape. For example, the Madeira–Tapajós Moist Forest ecoregion (with a 40.3 year detection lag) has an intensely fragmented matrix. Because MapBiomas requires a pixel to have at least two neighboring pixels of the same class to be labeled as forest, fragmentation in this region likely prolongs detection.}



Show that GEDI doesn't do well for the predictions.



The reviewers don't need the code for addressing the reviews themselves.


Uncertainty propagation - have the sd for all biomass pixels and bootstrap - run the model 100 times and plot a distribution 


## Tasklist before submitting
- visualization extended data code
- atlantic forest grid/data for land use comparisons
- edge removed/all pixels distinction
- utils.py
- redo patch 309 same-age

Priorities
- organize objects.ipynb
- check why the Bezerra grid is still not working well
- figure out why there are still gaps in nearest_mature_GEDI (and check if the sampling is getting too many of these pixels)
- figure out why we can't export one single image with the GEDI data aggregated to 10km²

## Thu, May 7

May be helpful to have a script with just the files like age_edge_removed and biomass, that are used repeatedly, to ensure consistency.

Write bash script for Sam to install everything in her new laptop

## Wed, May 6

The extended data/plotting maps code is an absolute mess.
I would like to wrap up the README and revisions code today and move on to writing tomorrow. Looks like by the end of today I will be able to have the code finished for the revisions and can send it to Brian for him to check before moving on to writing responses/editing the methods section.

Bezerra sampling - picking 10 random points per 10km² grid cell. Some of those will end up being in mature forests, therefore surrounded by mature forests and the results will be skewed like that.
I could sample only 10 points among what is now non-forest, but that may not also be realistic - we would be assuming there would be 0 deforestation in those patches, which is not true.
In the end, we can just **discuss** how those predictions are skewed because we don't know about the distribution of deforestation and how that will affect the regrowth capacity in those 10km cells.



## Mon, May 4

Organizing the code/writing README has been a great use of time. It is helpful to get the project to be manageable and to finish it this week.

So far, trying to decide what to include in the code that will be published with the paper and what to keep only in the revisions file.



## Fri, May 1

Time to move on to writing. When I get blocked like this it's because it's time to set up a deadline and just finish it.
I will have a version finished by next week so they can review it and we can make last alterations before sending it off before the June 9th deadline.

Check whether all grids are really needed for the final figure/which are for the reviewer only and should be in the review folder

Realized the model has been using the distance to DEEP mature forest (1000m in) rather than distance to edge mature forest. I will run the model with both to try and tell if there is a difference.



## Wed, Apr 29
Age is just not as well related to biomass when you consider GEDI in comparison with ESA CCI. That is interesting.

The lag with GEDI data is showing around 70 years, which I don't believe. Also the most important predictor became AET and surrounding cover was less important.

However I went to check the R2 of a linear relationship between just age and biomass and the R2 for ESA CCI is 7.8% but with GEDI is 0.3%. So biomass and age are basically uncorrelated.

However there is still an interesting plot when you get the mean biomass by age for GEDI, so that leads me to assume that the spread is just much larger.

![[000 Ana Did Science Today-51.png]]

so I will confirm if that is really the case - if it is I will just argue that GEDI is not as useful for this as ESA CCI Biomass, and this may have to do with some property of radar data.

Also noticed that the feature collection of ages over 1ha in area only makes sense for comparisons with ESA CCI, not GEDI (the whole issue is the downsampling)

Sampling GEDI NEEDS to be done with very small grid cells because there is a ton of autocorrelation with multiple sampling of the same plot.

OK - can't understand how in 2014 I found comparable (or superior) relationships between age and GEDI biomass, but right now it looks waaaaaay inferior to ESA CCI. I had found 1.5% for both - now I find 3-7% with ESA CCI and consistently less than 1% for GEDI.

That makes it quite clear how the model cannot really be fit with GEDI. Which surprises me, but still goes with the argument. Now I will fit the model with ESA CCI for each feature in the feature collection and see what happens. From there, I make my final conclusions and start to wrap up the responses to reviewers.

I concluded this after sampling GEDI with 1 grid cell per 10km but also stratifiedSample over the entire Amazon. it is definitely correct.

Sampling one pixel per feature collection will be hard, and it may take all night, but I will set it off now and see it in the morning. In the meanwhile I can comment code/write responses to reviewers/plan forecast code, and we are good to go.

Over this weekend I think I can take some heavier Vyvanse and focus for real on wrapping this up.

## Mon, Apr 27
Okay now we are ON. Getting the lag with GEDI, while selecting only the pixels near mature forests that have any GEDI measurements.

GEDI pixels are extracted from every mapbiomas secondary forest pixel, including those without nearest mature forest measurements.
- it is still weird to me how the nearest mature forest measurement was not possible to get wall-to-wall with GEDI. That needs to be 

fill out expense report and get refunded for qcbs


## Thu, Apr 23

Organized the code so I can see clearly what I was doing. Clearly the problem is solved by taking Vyvanse and coming to lab.

The GEDI data is much more sparse than ESA CCI Biomass - still trying to understand why the function to get the nearest mature neighbor did not work with GEDI data.

Now I have ready script to aggregate and export the data with GEDI biomass and the age pixels that are within the 1ha patches.


## Fri, Apr 17
Looking into how to estimate the mature forest biomass in the surrounding area for the asymptote. I could get the average GEDI L4A footprints, because L4B averages out for forest and non-forest pixels within 1km.

Got 10k average with GEDI L4A from 2015-2020 (it's mature forests anyways so that's ok). Exporting that. As everything exports now (need to finish that before we can move on with further analyses), I am looking into the future projections with the new dataset

## Thu, Apr 16, 2025

Taking one day to take a step back and organize my work and my goals.
1) Work on the daily research journal on Obsidian
2) Make tasklist for the reply to comments on article
3) Make otherwise work tasklist
4) Organize files
5) Organize code

### Work tasklist
- apply for GEE Partner tier
- email Jeff Cardille
- get SocSES membership - see if worth it

## Reply to comments tasklist
- make plot with sd per mean age - write down arguments, research the poisson distribution (done)
- make plot of mean biomass per age with different sampling methods
- estimate lag from GEDI data
- estimate lag with ages extracted from average biomass per polygon
- estimate lag per ecoregion
- read paper that was recommended
- make future projections with new dataset

## Wed, April 15, 2025
Get the mature forest biomass estimates from GEDI to re-run the asymptote reference values!


## Mon, April 13, 2025

Got reviews back. I need to compare the GEDI and ESA CCI datasets and see how the lag estimate varies. The main concern is that GEDI systematically underestimates the biomass in general for secondary forests in the Amazon, so the long-term implications of the lower intercept in the plot are unclear.

My first attempt at running the model with GEDI led to an estimated lag of 16, but I need to add more datapoints and ensure that it was done correctly because the average biomass ended up quite low (33, when from the previous tests I had done it was in the 60s)

I have confirmed that the data available for version 6 of ESA CCI Biomass is the same when obtained through google earth engine or downloaded from the website directly.




### Committee meeting - who can I reach for that can help me get field data?

forestgeo and plotnet (carbon assessment)
rainfor

2ndfor - where are secondary forests and when did they start regrowing?

robin and pedro - 2ndfor







find which pixels will be out of range (unprecedented conditions) that will cause random forest a problem.
careful with the areas that are beyond the training data for GAMS and 

why dont they use multiple indices?

Alto can help us put in contact with people to get regrowth areas

Ask people for data after 2015

We need to make projections for 2100

The ecoregion is a static dummy variable?
Should I make predictions for each ecoregion independently?


How has this be done in temperate forests? is there a similar model done there?

The same traits that are used to predict stability is a function of environmental conditions and forest height. we are considering how those things will be incorporated in the model.





ask about comparing 1985-2015 and then 2015-2025 for BULC-D (to make sure there are no incompatibilities as you change landsat satellites)

elevation
soil
total annual rainfall




for tomorrow - add amazon feature to gedi heights comparison
map mature forests by mapbiomas and get random forest with the climatic variables for them

![[000 Ana Did Science Today-50.png]]

GEDI over secondary forests detected by EU TMF and MapBiomas

weekend tasks
unite google earth engine projects and start to unite google account
organize obsidian and tasks for phd and life


planet subscription for following years
high rez data sources????
how are the probabilities estimated?



surrounding forest biomass takes into account fertility and climate
so I need soil type anyways.
solar radiation. soil moisture. precipitation. AET. drought length.
should I look 



hierarchical model potentially - evidence of departure from mean trend

gotta test the model with climate to make sure that the R2 is not too low
what are the right predictors to add - VPD? frequency of droughts?
what do people think are the right predictors?

Monthly is better than yearly - summary statistics

Random forest climate and mature forest biomass.
- including resilience may be too hard

Intensity or frequency of droughts is getting worse?

Can we incorporate tipping points?

discriminant analysis - see what contexts are possible if there are transitions in species composition.

CMIP6 data summary - what are the data sources
net carbon sink vs source - someone may have linked that to growth

fluxnet or ameriflux papers may say what are the main predictors that affect growth





[[Relatório Bienal de Transparência]]



New data for global forest age - overestimates for young growth.
https://www.nature.com/articles/s41559-025-02821-5







## COP NOTES


Aliança / Pacto Mata Atlântica / Araticum

CI

WRI

TNC

WWF


  

Paulo Henrique Amaral 

Amazon institute of people and the environment (Imazon)

Dados de vegetação securanda do sistema FloreSer/Imazon???

Os seis primeiros anos são "pousio" e não consideram como vegetação secundaria 

O estado com mais florestas secundárias é o Pará

3.4 milhões de hectares de regeneração - quanto disso é regeneração ativa? Conferir esses dados com Paulo Henrique, IMAZON, IIS [pamaral@imazon.org.br](mailto:pamaral@imazon.org.br)

O Pará é um grande laboratório, o que funcionar aqui funciona nos outros estados.

  

WRI - Global Nature Watch

(Dados de cobertura de florestas, cobertura de pastagem, biodiversidade)

[https://www.globalnaturewatch.org/](https://www.globalnaturewatch.org/)

  

A maior parte das áreas com potencial de regeneração natural assistida não tem potencial agricola

MST Restaura Amazonia

Jussara atrai polinizador e promove regeneração na mata atlântica

Forest Trends Association

A mata atlântica é o primeiro bioma brasileiro que está em regeneração

O que funcionou lá é que congregou todas as etapas (tecnologia, sociedade civil, também a crise hídrica em São Paulo)

Tem aceleradores, start ups. Falta escalar.

  

Rede Observatório de Pagamento de Serviços Ambientais

  



  

Precisa destravar o processo de produção de mudas - o ministério da agricultura coloca cultivar de especies nativas no mesmo patamar de especies exóticas! Precisa apoiar o produtor pequeno que faz mudas e vende pra coisas como re.green

Framework for ecosystem restoration monitoring FERN da FAO. O Planaveg é referência.

Pescadores artesanais plantam árvores frutíferas que são necessárias pra pescar

  

MMA põe BNDES como gestor do Fundo Clima. 261 milhões de reais para três projetos em floresta.

Empresas de tamanho diferentes. Bioterra é uma startup. Já está em bilhões de investimento. Se mantiver o mesmo ritmo, daqui a pouco vai ser um mercado de dez bilhões de reais.

  

INSA - Instituto Nacional do Semiárido

  

Abordagem multifacetada: empresas grandes como a ré.green mas também produtores pequenos

  

Essa COP tá tendo muitos resultados. Antes era muito focado em desafios e oportunidades, agora já estamos a dez mil pés e é voo direto.

  

1a stocktake global: acordo de Paris

  

Eixo 2: florestas

Eixo 3: agricultura

  

The expectations are high for the next presidency. No Brasil, nós temos um estado querendo fazer acontecer.

  

Um pequeno produtor quer reflorestar para fazer um bom microclima - manter água e temperatura mais amena.

  

Artigo 6: boa maneira de catalisar recursos para a restauração

  
  

MAPBIOMAS

Divides the work between  groups (one group does just pasture/non pasture, one does just mangrove/non mangrove, and so on)

Maybe I can reach out to the forest team?

Every year the maps are remade (new collection).

2008 moratorium - agreement to not buy soy from areas that were deforested after 2008.  
  
  


  

The presidency wanted to push through some of the political issues but that hasn't worked out so far. Also not many updates on that.

  

Some parties want the adaptation part to be a stronger part of the text.

EU, Canadá don't want it to be said explicitly, but to be included.

Japan is very against it.

Adaptation is about article 9.1. clear that developed countries should support developing countries - they don't want so much responsibility, when developing countries want more. Arab groups are very much for adaptation even if they are donors, maybe because they want to dominate the conversation?

  

Africa group is pushing for adaptation finance before indicators. EU and Canada want finance before indicators. Africa are worried that they may not be able to provide info on indicators so that would shut off funding.

  

Just Transition: transform agricultural/economic system is important so there is a need to monitor the entire system.

  

Arab countries are against the climate/gender funding part (no surprise)

  

COP presidencies may have decisions like TFFF that are not part of the COP treaties, and those may not be a part of the negotiations.

  

BAM - Belem Action

  

Mutirão: 4 items proposed to be in the agenda.

  

The cop president put letters out, one of them to explain what the concept is of mutirão.

  

Countries can individually add agenda items.

Article 9.1

Tax put on countries that restrict carbon usages

A space to talk about NDC systhesis report

A space to talk about BTR - biannual transparency report

  
  

The Brazilian agenda took these 4 items into the presidency consultation\negotiation session.

  

Mutirão decision: results of these negotiations on these 4 agenda items. Coming together on these more complex items.

  
  

There was a nice press conference with a mix of global North and South calling to phase out fossil fuels. Still the few countries who produce a lot of oil aren't involved

  

Lula is very directly involved in the negotiations, which is unusual.

  

Mecanismo de tecnologia: help transfer of technology to developing countries at their request

  

BAM - Belem Action Mechanism

Plan for Just Transition

  
  

Dados de ciência pro relatori

Iris

[iris.roitman@undp.com](mailto:iris.roitman@undp.com)

  

[Juliana.davis@undp.com  
  
  
](mailto:Juliana.davis@undp.com)Joyce Ferreira Capoeira

  

Ima Emilio Goeldi

  

IRegenera

Sociobio

Central do cerrado

  



Amazônia 4.0 - impulsionar bioeconomia com pesquisa (quarta revolução industrial)


A castanha do pará é geralmente coletada da floresta, não é plantada como monocultura.

  

Centro de Bionegócios da Amazônia em Manaus





Desmatamento zero

Concessão florestal

Muito dinheiro em combater incêndios. Mas realmente é complicado, enxugar gelo

Concessoes florestais e manejo florestal diminuem o desmatamento

Really scaling up is the issue. We need public private partnerships

Estabelecer modelos de restauração replicaveis

There are big companies but also small local colectivos como o pacto para a restauração da mata atlântica que precisam trabalhar juntos

É necessário que haja parcerias pra escalar de 140 mil pra 12 milhões 


  

IIS tem uma parceria sistemática com a PUC Rio

Crescimento de vagas de trabalho em sustentabilidade do Brasil

1 milhão de vagas novas até 2027

10% dos empregos verdes no mundo

  

É possível ter dupla titulação em sustentabilidade e geografia


  

ITV é bioeconomia

Denominação de origem fortalece cadeias de produção

O envio do tucupi pra outros lugares é dificultado pela falta de conhecimento dos microorganismos relacionados

Há muitas lacunas de conhecimento sobre o processo de produção de cacau e tucupi (polinadores, agrofloresta, comunidades bacterianas)

Subpolinização afeta muito a produção de cacau!!!!

  

Conhecimento da diversidade genética de especies que são extraídas é importante pra garantir que tem extração sustentável (peixes e tartarugas) 

  

Bioeconomia gera MUITO mais emprego

Many more jobs are projected to be lost by lack of investment in sociobioeconomy

Most sociobioeconomy jobs are invisible because they are informal

Challenges:

- statistical invisibility (lack of data - what is the real scale of sociobioeconomy in the Amazon?)

- insolvencia economica: produtos de alto valor que são perdidos por falta de infraestrutura (como o pirarucu)

- ilegalidade, invasões, crime organizado. 1200 comunidades manejam pirarucu. Falta segurança 

  

Ima Vieira

INCTNexus - recuperação pós degradação 

Como vocês determinam que área está degradada demais para regenerar sozinha?

  

Os jovens não querem mais ser camponeses

  

Indígenas ainda vão usar o fogo. Erika propôs o defeso para incentivar a 

  

A meta de biodiversidade é mais difícil que a de carbono. Carbono tem que ser feito com portfolios diversos (ativos em comparação a passivos)

  

Programa PROSPERA de apoio à bioeconomia.

  

  

Christopher Wood

  
  

Adalberto Val

[dalval.inpa@gmail.com](mailto:dalval.inpa@gmail.com)

  
  

André Giles

REGENERA

  

Pergunte nomes e maneiras de conectar com a Ima

[vieira.ima@gmail.com](mailto:vieira.ima@gmail.com)

  

Raúl Protazio

Concessão do governo de terra é uma boa maneira

Precisa segurança física e fundiária

Precisa investimento público em pesquisa e desenvolvimento 

  

In carbon credits, you must have a system where you are allowed to fail

The demand for carbon credits is growing

Countries are now buying a ton of carbon credits. The demand is higher than the offer

  

O que é compliance e o que isso tem a ver com mercados de carbono

  

World Bank: Debt for development swap - swap Dept for commitments on development (open fiscal space in the governments)

  

O pequeno e médio produtor tem uma dificuldade grande em acessar fundos do Fundo Clima

  

Muito dinheiro do fundo Bezos e BNDES pra silvicultura de especies nativas

  

A restauração pode ser facilitada pela filantropia no começo, quando o risco ainda é alto demais pro capital privado

  

Pequenos produtores se sentem sós e não tem ferramentas para ajudá-los com informações técnicas - tem um LLM da Salesforce que ajuda a informar os 

  

TFFF dá dinheiro constante ao longo do tempo e não entra carbono, é por hectare de floresta em pé

And 20% is for indigenous peoples, so it's made to be easy for small iniciatives to access

  

Combina capital público e privado

  

It's not a donation, it's a loan. Norway put conditions to make sure it gets some of its money back 

  

Norway makes medications with contents that are grown in tropical forests. I wonder how they are harvested

  

Colombia also wants climate swaps for fiscal space. Making changes in the financial structure

  

Prevent the commoditization and privatization of forests (indeed the wood becomes property of the funder - the indigenous can't use the wood for example)

  

Norway's International Climate and Forest Initiative (NICFI)

  

A Noruega disse que viu que há risco em participar no TFFF mas o risco de não participar é maior

  

O fundo dá liberdade a cada país de gastar como quiser. Mais de 20% pode ser enviado, se cada país decidir. Os países enviam um plano nacional anual de como usar esses recursos.

  

O Brasil tem ido muito bem nas negociações. É um líder em soluções também.

  

João Rezende  
  
Small companies make small amounts. Is that a problem?

  

Non timber Forest products - can they help? 

  

Mombak: In a trump context, are you scared there may be a decrease in value of carbon credits?

  

Brazil lacks lands to be restored safely/easily.

There is still too much risk.  
  
Aline Soterroni

  

O texto é um avanço em finanças de adaptação

  

O texto final está sendo negociado agora

  

We're at 12% reduction of emissions by 2035

  
  
  
  

Clientes querem indústria a grande escala

  

Burocracia de cada país pode ser um problema difícil

  

Directorios de cooperativas

Aliança global

GIZ, WWF

  

Carbon market is an older market

New actives will be more rentáveis no futuro

Agrofloresta é difícil de escalar

Ativos culturais de agrofloresta - não NTFP?

  

SPSTA - negotiations

  
  

Clima e saúde no Belém 10+ quinta feira dia 19 15h da manhã

James com projeto da Poly







## Jan 2nd, 2025

I would like to check how different are ESA CCI biomass estimates from field estimates. It is hard to do with GROA field because the coordinates are off and not many of them have measurements for the years for which we have biomass measurements, but I can do that with Agua Salud.

[[Profix]]

EU TMF has a very weird distinction between mature and secondary forests. It still has a lot of fragmented area for secondary forests
![[000 Ana Did Science Today-46.png]]
But check out this weeeeird boundary:
![[000 Ana Did Science Today-47.png]]

And this is Panama:

![[000 Ana Did Science Today-48.png]]

Now, RESOLVE Ecoregions classifies both Panama and Caatinga as tropical dry forests, but those are completely different.
I think I'll have central american dry forests as their own category until otherwise specified.
![[000 Ana Did Science Today-49.png]]


https://cihr-irsc.gc.ca/e/54312.html#a7
https://cihr-irsc.gc.ca/e/54340.html

Ideas for future projects

- Model all of Latin America - or all of the Tropics
- Predict future of forest regrowth under climate change
	- Asymptote submodel
- AI submodel
- Check differences in secondary forest extent and age x biomass estimates

Meet with SocSES

keep track of arguments. different datasets that have different estimations.



### Bernardo Strassburg, COP30 Green Zone

IIS - fez o Planaveg, e também planos de restauração para estados do RJ, PA, ES

Ciencia/políticas públicas

Primeira organizacao do sul global que lidera pra ONU uma analise global (global priority areas for ecosystem restoration)
- PLANGEA é resultado desse artigo
- envolve a priorização de restauração/conservação

From RIO 1992 SUMMIT:
- Climate COP
- Biodiversity
- desertification/degradation


18 milhoes de hectares na mata atlantica onde pode haver restauração (não são produtivas) mas são complicadas por diversos motivos:


![[000 Ana Did Science Today.jpeg]]

10-20 mil reais é o custo por hectare pra restaurar!

sequestro de carbono subóptimo - isso é por floresta secas?

baixa capacidade de modelagem dinâmica da restauração

Joice - que critérios o estado pode usar pra considerar se a restauração já foi bem sucedida ou não?

Como usar as informações de satélite parametrizadas com o solo

Modelagem do zero é uma questão importante.

Programa de Inteligência Natural
- centro cientifco e tecnologico pra escalar a restauração do mundo

2500 hectares de experimentos na mata atlantica!!
- Inspiração na Organização para Estudos Tropicais na Costa Rica (OTS)

Objetivos
- Redução de custos
- escalar para áreas desafiadoras (declivosas e alagáveis)
- aumentar qualidade da restauração (biodiversa e integrada)

Um dos motivos do BNDES colocar a restauração como projeto de alto risco é a alta incerteza nas previsões de sequestro de carbono. **Diminuir incerteza é importantíssimo.**


#### Planaveg

Thiago, geógrafo, responsável pelo Planaveg. responsável por florestas do ministerio do meio ambiente.

18, 1:45, zona verde, lançar áreas de prioridade pra restauração da Amazonia

Regeneração natural pode ser assistida ou não

Parte do plano é fomentar uma rede de pesquisa, e inteligencia espacial/monitoramento.















Regulamentação dos fundos para reflorestamento é prioridade. Segurança pra quem financia.

Fabricio Ferreira (Embrapa Amazonia Oriental)
lider to GT Silvicultura de Espécies Nativas

Monitoramento de projetos de reflorestamento - dados de satélite?
Focos de silvicultura iniciados, mas nunca consolidados -> como assim?

Marlucia Martins (MPEG)
Lider do GT Pesquisa e Extensão
- pesquisa com ciencias humanas (como trabalhar com o agricultor)
- que espécies?
- como considerar fatores economicos para restauração em escala?

Fatores principais
- Ecologia
	- aspectos funcionais das interações entre espécies (plantas, polinizadores, herbívoros)
- Etnoecologia
	- a floresta é cultural. o manejo da floresta é milenar. como o manejo das pessoas afeta a floresta
- Tecnologia
	- é difícil reproduzir certas espécies. como resolver isso pra apoiar a diversidade?
- Socioeconomia

FAPs - FAPERJ, FAPESP, FAPEAM













Compare the performance of the model on Atlantic Rainforest vs
Amazonia, and how much worse does one do when trained on one, but
tested on the other. Discuss what that may mean for extrapolation to
different tropical forests in the Neotropics


out
including climate change to the regrowth model

use maps of drought probablity to determine where regrowth will happen and there is less probability of drought
- how good are they? are the IPCC maps 1k x 1k?

machine learning - fits super well but doesn't estimate the lag







## Thursday, Oct 23rd (Solvathon)

There was fake news on a "coming ice age" back in the 70s.

The undergraduate conservative organizations tried to get people angry to get dramatic videos to post online.

The Greening of the Planet Earth: you're always able to find "specialists" that will be just wrong. Or scientists that can get what they say out of context.

Shifting goalpost: there is no warming... if it exists it's negligible... not manmade.... if manmade it's a positive?...

Denial kept the logic with all the other beliefs -> if you are against government regulation, for family and god and progress and capitalism, then of course climate is fine
- environmentalism is a "trojan horse" for communism!

What changed a denialist?
- higher education (phd program)
- changing social groups
- changed political and religious ideology one issue at a time (first noticed that there were entire systems that kept people poor, that poverty wasn't a result of lack of virtue. then felt empathy for a gay undergrad that got kicked out of their home)
- took years to undo the opinions on poverty, gay marriage, war on drugs, until they got to climate change. Once that happened, he stopped looking exclusively at the denialist sources and started consuming more diverse media sources.

Solutions
- offering a better community
- make arguments about climate change a more appealing narrative - tell a story, and bring down one point at a time.

All scholars in Columbus time knew the world was round, and large - meanwhile Columbus thought the world was "pear shaped" and smaller. Denialists today however say "Columbus alone thought the world was round when the consensus at his time was that it is flat" meaning "well if you disagree with everyone else maybe you're just smart and special?"


GPT - Generative Pre-trained Transformer

Currently, small nuclear power plants are still not viable for AI demands.

Regulation of misinformation may require judicial intervention - Alexandre de Moraes "Inquérito das Fake News".

Digital Sovereignty: more data centers in the country. Data centers however do not mean sovereignty, and there is much more attack to the vulnerable people in a country by building data centers.

Public concerns about climate misinformation:
- hipocrisy - "they talk about climate but they take private jets to the COP"
- "Canadian oil is more ethical than the others"
- Climate action is expensive (but governments could afford it but give tax breaks to banks instead)

Increasing palpability of the climate crisis isn't leading up to more action.


Uncertainty is important politically - it can make people pause. When people are at risk and have lost things, they want certainty.

Do we need more policy or just, idk, a judge/prosecuter that will make the law work?? maybe we already have policy?

Advice:
- learn to communicate
- keep a thick skin
- let people express where they are coming from

Solastalgia -> loss of a place while being in that place



- Brazilian working on forest restoration. I am working in an interdisciplinary field
- It would be awesome to learn from the UNFCCC. I have confidence in my science background but would like to have a stronger base in policy, and understanding how to translate my work to be applied. I am preparing to attend COP30 in Belém











ask fiona about what to do for bieler




how come rio has more diversity than manaus??? weird

hydnora africana
welwitschia
dipteryx evolved to be very conductive





Past land use type is probably most often mosaic of land use, other perennial, other annual.
Why may it be wrong? why is this classification what it is - neighboring types?



#### Evan Gora - lightning and giant tree death in a changing world

with increasing droughts, dont lightining cause fires in the tropics?

each strike damages over 20 trees!

16% of carbon lost in a tropical forest (BCI) is due to lightning strikes

what could be confounding variables for lightning frequency vs biomass - rainfall? more rainfall means more biomass though!

Brienen 2015 Nature - mortality increase

Temperature is important (Sullivan 2020) but storms must be considered too (confounding)










https://news.mongabay.com/2025/09/new-study-pinpoints-tree-planting-hotspots-for-climate-and-biodiversity-gains/



check if it's different with the same dataset or if sampling more than 10k may help


remove one predictor at a time and use age as a fixed constant to see the relative importance of each predictor.

set time to 1 or ise mean



r$> print(vif_df)
                                  Feature       VIF
mean_def                         mean_def 21.408903
mean_srad                       mean_srad 16.466512
mean_aet                         mean_aet 11.639771
mean_vpd                         mean_vpd  4.983875
phh2o                               phh2o  3.928777
mean_pr                           mean_pr  3.448477
mean_temp                       mean_temp  3.249350
nearest_mature             nearest_mature  2.882327
cfvo                                 cfvo  2.813902
ocd                                   ocd  2.700906
sand                                 sand  2.675421
clay                                 clay  2.342810
ocs                                   ocs  2.330510
mean_soil                       mean_soil  1.858630
distance_deep_forest distance_deep_forest  1.828729
nitro                               nitro  1.659590
soc                                   soc  1.659462
cec                                   cec  1.655185
sur_cover                       sur_cover  1.652367
floodable_forests       floodable_forests  1.499755
ecoreg                             ecoreg  1.480908
mean_pdsi                       mean_pdsi  1.365531
num_fires                       num_fires  1.247060
protec                             protec  1.149776
indig                               indig  1.146306
age                                   age  1.114676
topography                     topography  1.087841



Highly correlated feature pairs:
distance_deep_forest and nearest_mature :  -0.51 
distance_deep_forest and phh2o :  0.47 
distance_deep_forest and mean_srad :  0.41 
biomass and nearest_mature :  0.57 
biomass and mean_def :  -0.4 
biomass and mean_srad :  -0.42 
nearest_mature and phh2o :  -0.6 
nearest_mature and mean_vpd :  -0.45 
nearest_mature and mean_def :  -0.68 
nearest_mature and mean_srad :  -0.6 
cec and mean_def :  -0.42 
cec and mean_pr :  0.4 
clay and sand :  -0.6 
cfvo and mean_soil :  0.43 
cfvo and mean_srad :  0.59 
cfvo and mean_aet :  0.47 
nitro and ocd :  0.52 
nitro and soc :  0.41 
ocd and ocs :  0.58 
ocd and sand :  -0.46 
ocd and soc :  0.45 
ocs and mean_pr :  0.41 
phh2o and mean_def :  0.67 
phh2o and mean_srad :  0.58 
phh2o and mean_pr :  -0.55 
phh2o and ecoreg :  0.41 
sand and mean_vpd :  0.47 
sand and mean_def :  0.61 
sand and mean_pr :  -0.42 
mean_soil and mean_srad :  0.41 
mean_vpd and mean_def :  0.65 
mean_temp and mean_aet :  0.62 
mean_def and mean_srad :  0.65 
mean_def and mean_pr :  -0.63 
mean_srad and mean_aet :  0.52 
mean_pr and mean_aet :  0.45 




- get feature importance with land use
- get predictions based on 2023 ages
- I wonder if the model will predict well the biomass from ESA CCI for 2022

email rees



GWR - how is that different from mechanistic?
how would this perform with early years?

## Friday, Aug 22, 2025


- Removed B0 because it is not used in the analysis. the average biomass for year 1 for secondary forests is 5 (very low!), so the intercept is unnecessary.


### Fitting field and satellite simultaneously

I am noticing that theta and lag have an interaction. The value of lag depends on the value of theta. To find what is the most likely real lag in regrowth, I should use both.

I picked the average biomass per age for the satellite to obtain this curve ()

![[000 Ana Did Science Today-42.png]]





The lag value that maximizes R² for the satellite data is 28 (theta is )
The theta value that maximizes R² for the field data is  (lag is)




- can't just fit theta independently from the satellite data because it could affect the results
- can't just fit lag without theta because theta affects lag
- can't fit both together because satellite has much more datapoints, so the effect of the field data becomes less important.
- restricting data to smaller values doesn't work (still causes local minima)


![[100.png]]![[5.png]]![[20.png]]

![[no_subsampling.png]]![[field_fit.png]]
### Field sites

Two sites in the Amazon have repeated measurements - that is not enough to add to the paper, so I just took note and am moving on.

![[000 Ana Did Science Today-41.png]]
### Monday, Aug 18, 2025


Finalizing GEE - sampling and reprojecting.

Realized that extracting with pixels from a grid works just fine - only what happens is there is an overrepresentation of isolated pixels vs. aggregated pixels when you sample at very high resolutions (say 1km).

When sampling at 10km (pixels below) you avoid resampling the same agglomerate (which have the same history) while also avoiding overrepresenting isolated pixels.

That's the sweet spot for proper representation of the secondary forests.


![[000 Ana Did Science Today-39.png]]

Also I realized I can't sample per UTM zone because they divide the amazon in quarters and end up oversampling dense areas if we are sampling an equal number of points per UTM zone:

![[000 Ana Did Science Today-40.png]]

so we should use the 10km grid, 1km grid, and go with it the way it was before.

### Thursday, Aug 7, 2025













fit theta separately -  make new script for that.

type 3 model - show R2 per variable (on a table)
- land use comparisons with atlantic forest and amazon

make sure code is reproducible - edit everything in Janus

write Methods
- field data cleaning

take Fiona's edits


















straight "sample" would work but it is too heavy. Can't sample them all




- When to argue that the Amazon is the correct region to do this work on - do I need to do that at all?






run the figures again after fitting theta
















## Jul 28, 2025 : Aug 3, 2025


Realized that some of the difference between the 10k sampled dataframes and 1k sampled dataframes is the way that data processing is treating it.

I think the issue with the differences in 1k and 10k is the resolution and projection and the image, and resolution and projection of sampleRegions. I am exporting a reprojected version of the image, and will make more tests tomorrow to make sure the reprojection, resolution and everything matches with the sampling and the image so there are no inconsistencies.



How to add the magnitude of the effect (positive or negative)?
- shows slowing down and asymptote after 60 years on average (matches xy study)
- Accounting for the time lag in regrowth detection, we estimate that secondary forests in the Brazilian Amazon are actually more extensive (due to the likley presence of many undetected regrowing areas) and grow faster (due to under accounting for the accelerated early growth phase ) than previously expected. 

### Thursday, Jul 31, 2025

With age as the only predictor and climatic region asymptote defined, R2 is 10\%. With age and whole amazon, it's 2\%.


Asymptote and surrounding forest cover change everything.

the locally estimated asymptote model improved R² from 31\% to 42\% with all predictors included (\autoref{fig:figure_2_model_performance.png}).

We would miss on the very important signal of age if we are considering climatic variation across the entire basin, because then we are pretty much just modelling variation in biomass across the basin

Screenshots from satellites figure 1




### Wednesday, Jul 30, 2025

r$> # Identify highly correlated features
    find_highly_correlated(corr_matrix, threshold = 0
    .3)
Highly correlated feature pairs:
asymptote and biomass :  0.32 
asymptote and phh2o :  -0.47 
asymptote and sand :  -0.35 
asymptote and mean_srad :  -0.48 
asymptote and mean_vpd :  -0.42 
asymptote and mean_def :  -0.62 
biomass and phh2o :  -0.4 
biomass and mean_srad :  -0.41 
biomass and mean_def :  -0.4 
nitro and ocd :  0.52 
nitro and sand :  -0.32 
nitro and soc :  0.4 
phh2o and sand :  0.39 
phh2o and clay :  -0.37 
phh2o and cfvo :  0.35 
phh2o and mean_srad :  0.58 
phh2o and mean_vpd :  0.38 
phh2o and mean_def :  0.67 
ocd and sand :  -0.45 
ocd and clay :  0.38 
ocd and soc :  0.44 
cec and sand :  -0.32 
cec and soc :  0.31 
cec and mean_def :  -0.4 
sand and clay :  -0.59 
sand and mean_srad :  0.33 
sand and mean_vpd :  0.46 
sand and mean_def :  0.6 
clay and mean_vpd :  -0.38 
clay and mean_def :  -0.38 
cfvo and mean_srad :  0.59 
cfvo and mean_soil :  0.42 
cfvo and mean_aet :  0.47 
mean_srad and mean_soil :  0.41 
mean_srad and mean_vpd :  0.32 
mean_srad and mean_aet :  0.53 
mean_srad and mean_def :  0.65 
mean_temp and mean_aet :  0.62 
mean_vpd and mean_def :  0.64



### Monday, Jul 28, 2025

#### Questions for supervisory meeting

- the delay is 27 on average with the NN asymptote, but not with others - is that a concern? should that be considered?
- is my use of the word regrowth too repetitive? is it bad that I am interchanging regrowth and regeneration sometimes?
- add 37% belowground biomass to estimates
- one mature biomass estimate for 10km - why that?
	- good enough. also didn't do a sensitivity analysis.
- is the climate data explanations in the table good enough? do I need to write them out loud as well in the methods?
	- write a list of the variables in the main text.
- add how much is expected to be active reforestation?
	- active reforestation is so limited that we don't care (cite something)
	- don't mention that
- Sensitivity analyses - pastureland assuming all are 0 years old or all are 27 years old. Upper and lower bounds can be shown with an error bar on the barplot.
- X % of pasturelands are above Y MgC/ha
- Should I cite TMF as well as Mapbiomas as an example of binary classification?
	- the same happens with EU TMF
- How to explain the scale - the model was trained with ages at 30m resolution and biomass at 100m resolution, and then predictions are made at 1km resolution.


Approach that other people have taken when you scale down to local.

Time signal is barely observable until you consider the regional variation in conditions. Cite Robinson when talking about variability being important.


Write a paragraph about why Robinson's methods aren't as good - m value, shape forced. And remote sensing is still important.

Their asymptote doesnt exist for the amazon, no plots that old.

Their R2 for early years in the Amazon is very low - probably lack of data points? I wonder how many were used to train the model at that scale.








### Monday, July 21st, 2025

Dr Madhur Anand at University of Guelph does really cool work with socioecological systems. I met her PhD candidate Jessica Guezen. Should look into her work
https://anand-lab-globalecochange.uoguelph.ca/projects/


With and without randomized age - with the single asymptote, how is age not so important? if it's multiplied by everything, how come doesn't it change things, why?

compare with normal age vs randomized age plot.


## Jul 7, 2025 : Jul 13, 2025

### Friday, July 11th, 2025

Directionality of coefficients - Parameter table

Time of fastest growth rate - 27 years ??? that could be due to the fixed m value at 0.67 - that gives theta = 3, which is not what we saw.

R2MSE - 1x1 line is more accurate. it's a high bar. I can calculate R2MSE and that will be a more complicated metric since with R2 the intercept can just be changed, so our predictions should be better than theirs. 

our fits are very good within age classes.

Our conclusion is different - we fit m for the Amazon and it's smaller. our results add to the literature in different and substantial ways.

- field plots are not spread homogeneously across the Amazon - remote sensing is super broad and needed given limitations of sampling.
	- Show the distribution of plot sites in the Amazon and the ecoregions that are underrepresented - add to SI
	- could be added to the main text with environmental layers too
- remote sensing has limitations and needs to be well understood there is a plot. There is a non-zero intercept in field data (robinson) but it could be worse in remote sensing
- we find good fits at early stages using remote sensing by introducing the lag - our R2 at the first 10 years would be higher than 0.22.

main conclusion of their paper (27 year old) may be an artifact of an assumption they made with the m parameter.




it has been shown that secondary forests are important  (mean it as a strength)
- here is how we build on it: it's a hot topic and we have done the new next thing on this topic
most of our understanding of forest dynamics comes from the global north, from ara with many years of data - remote sensing is specially important for this locations

remote sensing DOES capture intermediate regrowth rates!!!


Ask brian for cover letter suggestions from nature



Err on the side of confidence




### Wednesday, July 9th, 2025
Robin Chazdon
Lawrence Poorter
Luciana Gatti
Bernardo Strassburg
Pedro Brancalion
Catarina Jakovac
Katrin Fleisher
Marcos Longo
Maria Uriate
Yadvinder Malhi
Jeff Chambers

Susan Cook-Patton



### Tuesday, Jul 8th, 2025

Different herbivores target trees at different ages. I wonder how much that affects regrowth at small scales in the Amazon today.

Genotype-environment relationships
- redundancy analysis
- LFMM - latent factor mixed model

Beautiful way of showing methods - divided slide in 4 quarters

genetics used to determine the range of adaptation of subpopulations in a species

Variable partitioning - look into this to try to explain the relative contribution of different predictors in the regrowth model





### Monday, Jul 7, 2025

#### Elena Bennett

**Socioecological systems ecologist** - science not done in isolation (by groups with different expertises)

==Emergent properties== - when interactions make something new and interesting happen in a system (the snow melt causes decrease in albedo and higher temperatures, for example)

[Mace 2014](https://www.science.org/doi/10.1126/science.1254704?url_ver=Z39.88-2003&rfr_id=ori:rid:crossref.org&rfr_dat=cr_pub%20%200pubmed) - talks about integrating frameworks with people and nature.

[Bennett and Reyers](https://besjournals.onlinelibrary.wiley.com/doi/full/10.1002/pan3.10611) - People WITH nature: expands on Mace 2014.

Cool plot showing the presence of different tree species vs. the amount of times the trees are mentioned by people around Montreal - much more mentions of trees like ash and apple in relation to their abundance!

==What is the shape of the relationship between natural and human drivers of ecosystem services provision?==

==Rieb et al 2023== - Compare natural capital (say native pollinators) and human capital (say honeybee hives). Understanding how those two insect populations interact, if they compete, can avoid management surprises and help plan land use better (if you want max pollination, what should you go for?)

==Comberti et al 2015== - Services to Ecosystems: How can people enhance soil quality, restore ecosystems

==Locatelli 2014== - Mental wellbeing as an ecosystem service

==Normyle 2022== - What nature does for people isn't separable from what people do for nature

==Stoecki 2021== - Nature and people are interconnected - and we get wellbeing from taking care of the environment! that's a benefit

Braiding sweetgrass talks about benefits that nature provides for people.

Galang (her phd student) is working on how the local people participating in workshops with researchers are helpful for people to have a better idea of how their lives are intertwined with the local nature.

**Conclusion: Her research is on how relationships change landscapes AND people.**
- what are the interactions between human and natural capital
- how do people enhance ecosystems
- what indirect benefits can be gotten (mental wellbeing)

**Resnet** - canadian network to monitor and manage ecosystem services in Canada


[Society for Social Ecological Systems](https://socses.org/) - New international network!!!!!


#### Statistical Ecology

CCSE - Canadian community of statistical ecology (links members of SSC and CSEE)

simon.bonner@uwo.ca - ask about membership and dinner at baton rouge

Did not mention PhD students in it - postdoc and on.

Most important developments in statistical ecology
- latent variable models (spline and additive, mixed, discrete (hidden markov))

Problems in ecological stats
- lots of data - how to turn it into knowledge?
- standardize analysis so it's easy to replicate
- how to tell causal relationships in complex systems?

How will statistical ecology change
- more interdisciplinary (more engineers/comp scientists)
- more dificsion between data-intensive (deep learning) and mechanistic methods (causal inference)

#### Sofia Ruiz Suarez - Informed AI

==How to incorporate knowledge of the system into the structure of a pattern recognition/classification task?==

**Informed AI** - hybrid of data-based and prior knowledge.

Can be useful for:
- smaller datasets
- poor-quality data

Methods are:
- adding extra input data
- add a new knowledge based penalty term to the loss function
- change network architecture
	- bayesian - use of priors (constrain parameters)
	- Transfer learning: can introduce priors when data is scarce
- final hypothesis - output evaluating against existing knowledge

This has been used to classify copepod images into species for example

sofiars.quarto.pub/informedai


#### Pedro Peres Neto - Larger and more sophisticated models for biodiversity science

- Not much variance can be explained by our models!!

Need models to be BIGGER and/or MORE SOPHISTICATED.

There are a ton of models that look at very different predictors. A bunch of them correlate!

**Interpretation can be challenging:** temperature can limit physiology at colder ends of the range, but limit food availability at higher ends of the range!

How can that be improved?
- Higher order interactions - can build complicated models with simple data
- Collaboration and sharing - common platform to share interpretation
- From interpretation to decision-making
- Models need to be validated, not just novel
- Integrate mechanistic insights and complex models for causal inference
	- we use underlie, highlight, correlate, mediate - but never CAUSE!

Big models need to be interpretable and actionable!!

**Hidden Markov HMM** are useful for identifying ecological time series
- probability of observations over time

**Mixture models** have groupings (for example, long lived vs. short lived species)
#### Evolution

Graham Bell said that physics/chemistry are the first science, while evolution/economics/linguistics are the second science and 



## Jun 30, 2025 : Jul 6, 2025

### Friday, Jul 4, 2025

Could be interesting to fit the model separately for wet and dry tropical forests within the Amazon

## Jun 23, 2025 : Jul 29, 2025


### Wednesday, Jun 25, 2025

Look at the histogram of biomass for pasturelands - how many of them are regrowing forests?

Plot age vs area - histogram is a negative exponential

### Tuesday, Jun 24, 2025
Sent out full version of manuscript and have some version of the CSEE talk that needs further reviewing and comments.

### Weekly Goals

- Final checking
	- [ ] Check whether the behavior of the inclusion of yearly climatic data is making sense
	- [ ] Should I remove from analyses pasturelands with more than 50-100 Mg/ha (which are probably undetected secondary forests anyways?)
	- [ ] Understand whether categorical variable filtering and removing columns with less than 100 entries is doing the same thing
	- [ ] Introduce multicollinearity filtering into data import
	- [ ] Decide whether to use Pearson's correlation r or VIF
	- [ ] Check whether distance is to be included as distance to nearest mature or distance to deep mature (also check the maximum distance 32767)
	- [ ] Refit theta with field data
	- [ ] Check why terraclim is not being exported with field.csv
- Extended data
	- [ ] Observed vs. predicted plots (for satellite and field, lag-corrected and uncorrected, with R2)
	- [ ] predicted vs observed trajectories for the field plots with series data
	- [ ] predicted vs observed values for all field plots
	- [ ] R2 for all 4 asymptote aggregations
- Check error patterns. Is there more error found in:
	- [ ] slower areas?
	- [ ] areas of lower initial biomass?
- Last expansions
	- [ ] Different land use aggregations - show that land use doesn't work
	- [ ] Atlantic forest estimates


## Jun 16, 2025 : Jun 22, 2025

### Friday, Jun 20, 2025

Carmen's research group on indigenous peoples: https://cicada.world/
### Thursday, Jun 19, 2025

also land use isn't randomly distributed (correlated with some of the other variables)
discuss relationship between land use and surrounding forest cover (possible in the Atlantic forest, but it's quick to test for it so I'm not going to discuss it as a possibility)

make total biomass maps and barplots with total carbon in mature forests, secondary and pasturelands.

#### Flavio Affinito's Exit Seminar

Pereira Science 2024 - Ecosystem Services
Leclere 2020 Nature
Affinito 2024 Nature Eco Evo - global monitoring framework
Chaplin-Kramer 2022 Nat evo eco

Monitoring systems
- Organize data
	- repositories, standards, interoperability
- Analyse change (need people working on the right questions)
	- estimate trends, detect change, attribute cause
- Interpret
	- predict trends, estimate uncertainty
- Decide
	- policy making

Flavio worked on the different steps of implementation of ecosystem monitoring systems.

##### Organize

Ontologies should allow models to be INTEROPERABLE. Very important for people do be able to work together to make a result rather than a bunch of independent isolated little maps!!!

Ontologies are conceptual frameworks that can apply to multiple ecosystem services (affinito 2025). This can help organize data.

![[000 Ana Did Science Today-38.png]]

Essential Variables: critical for observing and understanding a part of the Earth System (like tree canopy cover)

##### Analyse and interpret
Model to predict consumer demand and instrumental value based on ecological supply and vice versa

Market fluctuations drive the price up and hide the decline in salmon population.

Modelled abundance of fish. Tried a bayesian approach with multiple levels (including or not certain variables for example). 

ES monitoring is compromised at the local scale because of poor planning of research and disconnected work.

**[Intergovernmental Science-Policy Platform on Biodiversity and Ecosystem Services](https://ipbes.net/) (IPBES)**

Models didn't converge due to identifiability - that may not matter. Interesting to look into it.



### Wednesday, Jun 18, 2025

Got the figures to a point where editing more won't make a difference. From now on, it's just writing.

Still noticed some inconsistencies between the 1k grid and the 10k grid:
![[000 Ana Did Science Today-37.png]]

This is with the 1k grid. why??

well, it does seem to fit better the average biomass of the remote sensing curve - I do not know why it is so much different from 10k though. Gotta look into that
### Tuesday, Jun 17, 2025

Katie's help with QGIS has been invaluable!!!

### Monday, Jun 16, 2025

- check whether type 1 model building or permutation importance are better for figure 1
- clarify in the legend what is nearest neighbor asymptote
- distribution of age across climate is not completely random - 

Predicted vs observed with theta = 1: show how some of the initial values are missed a bit and we need to fit again to get a proper value with the 

for our projections, we use all the data and theta turns out to be 1.1.

fit theta again and see how it goes. - discuss how it changes things after 10-20 years.

### Weekly Goals



## Jun 9, 2025 : Jun 15, 2025

### Friday, Jun 13, 2025

I do not know why the previous curve looks better than the one we have now.

![[000 Ana Did Science Today-32.png]]

![[000 Ana Did Science Today-33.png]]

I remember when doing that curve that sometimes it would work out and sometimes it wouldn't. I think it's because of theta - maybe adjusting it, it would look better. Random chance led me to the right place.

Okayyyyy we were including the atlantic forest by accident!!!! Excluding it we get:

average biomass per year
![[000 Ana Did Science Today-34.png]]


average biomass per site, per year (for repeated plots per site)
![[000 Ana Did Science Today-36.png]]

all points in the Amazon
![[000 Ana Did Science Today-35.png]]

### Thursday, Jun 12, 2025

Now I am concerned that I see different orders of importance for different parameters if I fit the data twice in the same exact way.
![[000 Ana Did Science Today-30.png]]
![[000 Ana Did Science Today-31.png]]

these are two sucessive runs of the same script - in different times, they are similar, but solar radiation, climate and phh20 have different effects. This could be due to local minima?

I could check this by running it repeatedly, saving the relative importance for each iteration, and seeing how it changes over time. Maybe averaging it would be a good idea? Should ask Brian.

Particularly, for amazon-wide asymptote, it looks like the most important factor varies from phh20 to mean climatic water deficit.


- do not include error bars for historical data - explain it was removed for clarity of visualization
- change line texture

### Wednesday, Jun 11, 2025

Finished exporting grid, amazon and land use data. Ready to make last comparisons and data exports.

Tried to do what Brian recommended, the iterative addition of predictors in order of the one who explains the most R2 by itself at first, but then it's overwhelmingly sur_cover (0.39) and the others are way less important in comparison. Keeping permutation importance and the percentage of that as a better representation, if it isn't misleading.

### Tuesday, Jun 10, 2025

Learned the scale needs to match - sampling a 100m resolution image at 30m resolution just won't work.

Trying to reduce the resolution of everything to 30m before sampling at the grid.
DONE: It was just a matter of making sure the grid was being sampled at the correct projection, and that the image that the grid would overlay was also at the correct projection AND scale. Need to be really deliberate about every step and have mapbiomas_2020 as the reference image.
### Monday, Jun 9, 2025

- Taking a quick break to read Jorge's writing for lab meeting, and to prepare for supervisory meeting today.
	- Will fit theta = 1 or 1.1 based on field data
	- I am bringing up the Atlantic Forest in the model performance although it is not a major point - keep it short.

I went back to check what is wrong with the export of biomass data.

I can tell it's something with reproject - when reproject wasn't done and the export was based on only the original crs and transform of biomass data, the result table got the values of the unreprojected data.
Reprojecting biomass to the extent of age before exporting reduces R2 - it is best to select it right away from the grid without changing the resolution at all.

realized I need to reduce ESA_CCI at its original 100m resolution and age at its original 30m resolution separately to make the csv files.

trying to get over that issue by reducing images separately and then merging them into a single csv file.

Figured it out: it really had to do with the capacity of GEE to export large feature collections, it was about computation. It was simplifying it too much, and with increasing tileScale and reducing the data feature by feature that worked out well to ensure precision.

- note that using sampleRegions instead of mapping reduceRegion somehow is slower! No idea why.
- it takes longer to export the csv files with high tileScale, but it is more precise, so it is what it is.

Somehow the issue remains:
![[000 Ana Did Science Today-29.png]]

not sure why 10k grid sampling is showing systematically larger biomass values than the 1k grid sampling. Will figure that out tomorrow.

So far my best bet is to pick one value per 100m (using the projection of ESA_CCI and just transform for each pixel to the geography of the 30m pixel)

somehow the issue remains. It is making things with the 1k grid have systematically lower biomass than the 10k grid. I have no idea why but I will have to rethink resampling and exporting the data as csv.
### Weekly Goals

- Final checking
	- [ ] Check whether the behavior of the inclusion of yearly climatic data is making sense
	- [ ] Should I estimate delta based on observed biomass in 2020 or expected?
	- [ ] Should I remove from analyses pasturelands with more than 50-100 Mg/ha (which are probably undetected secondary forests anyways?)
	- [ ] Understand whether categorical variable filtering and removing columns with less than 100 entries is doing the same thing
	- [ ] Introduce multicollinearity filtering into data import
	- [ ] Decide whether to use Pearson's correlation r or VIF
	- [ ] Check whether distance is to be included as distance to nearest mature or distance to deep mature (also check the maximum distance 32767)
	- [ ] Refit theta with field data
	- [ ] Check if field plots with outlier values could be off by a factor of 10 (are they all in the same area? do they come from the same study?)
	- [ ] Check why terraclim is not being exported with field.csv
- Visualizations
	- [x] Force the data through zero - for the asymptote it doesn't matter if the values are negative ✅ 2025-06-13
	- [x] type 1 for the barplot : add the one that explains the most, one at a time, until you get the max R2 value ✅ 2025-06-13
	- [ ] Determine whether it's best to aggregate to 10km for visualization by averaging or by picking one random pixel per 10km.
	- [x] Should I keep theta = 1 or 1.1? ✅ 2025-06-09
- Extended data
	- [ ] Observed vs. predicted plots (for satellite and field, lag-corrected and uncorrected, with R2)
	- [ ] predicted vs observed trajectories for the field plots with series data
	- [ ] predicted vs observed values for all field plots
	- [ ] R2 for all 4 asymptote aggregations
- Check error patterns. Is there more error found in:
	- [ ] slower areas?
	- [ ] areas of lower initial biomass?
- Last expansions
	- [ ] Different land use aggregations - show that land use doesn't work
	- [ ] Atlantic forest estimates

## Jun 2, 2025 : Jun 8, 2025

### Sunday, Jun 8, 2025
Looking into the R2 with the different grids.
- the alignment looks correct - checked by exporting the feature collections and seeing if there were big discrepancies. ==By looking at the exported value, I could see there is a discrepancy in the average biomass value in both samples.== Need to determine how to make sure biomass is exported correctly and why is it different with the different grids.
- Also was helpful to print the values for specific coordinates in addition to mapping, since the geemap inspector tool can aggregate values for visualizing

### Wednesday, Jun 4, 2025

- Preparing next steps - have organized the goals from Monday to prioritize tasks.

Will pause on checking results, and focus on organizing things and writing the paper. Really narrowing down on the last tasks to be done so that the code and the paper are ready to be sent off.
Updated README so it can be used to plan how the last tasks will be done and to use it as reference for the methods of the article.
Writing structure of methods and results based on README.
Also adding to extended data the maps and plots I want to add there.

### Monday, Jun 2, 2025

Lab meeting and supervisory meeting
- realized that since there is less influence of climate on NN asymptotes, future predictions will need to be independent of climate change. That changes some of the final messages: instead of trying to affirm that the expected values are true (they are not!) just use them to compare different scenarios and argue for the importance of considering these regional trends and show the larger regrowth potential than previously estimated based on exclusively previous conditions.



### Weekly Goals

- Final checking
	- [x] Check R2 with different levels of sampling (1k, 10k) ✅ 2025-06-09
	- [ ] Check whether the behavior of the inclusion of yearly climatic data is making sense
	- [ ] Should I estimate delta based on observed biomass in 2020 or expected?
	- [ ] Should I remove from analyses pasturelands with more than 50-100 Mg/ha (which are probably undetected secondary forests anyways?)
	- [ ] Understand whether categorical variable filtering and removing columns with less than 100 entries is doing the same thing
	- [ ] Introduce multicollinearity filtering into data import.
	- [ ] Check whether distance is to be included as distance to nearest mature or distance to deep mature
	- [x] Check multicollinearity (organic carbon density vs bulk carbon density?) ✅ 2025-06-04
	- [x] Do a bit more confirmation of whether nearest_neighbor/smoothing is being done correctly/as expected. ✅ 2025-06-04
- Visualizations
	- [ ] Force the data through zero - for the asymptote it doesn't matter if the values are negative
	- [ ] type 1 for the barplot : add the one that explains the most, one at a time, until you get the max R2 value
	- [ ] Determine whether it's best to aggregate to 10km for visualization by averaging or by picking one random pixel per 10km.
	- [ ] Should I keep theta = 1 or 1.1?
- Extended data
	- [ ] Observed vs. predicted plots (for satellite and field, lag-corrected and uncorrected, with R2)
	- [ ] predicted vs observed trajectories for the field plots with series data
	- [ ] predicted vs observed values for all field plots
	- [ ] R2 for all 4 asymptote aggregations
- Check error patterns. Is there more error found in:
	- [ ] slower areas?
	- [ ] areas of lower initial biomass?
- Last expansions
	- [ ] Different land use aggregations - show that land use doesn't work
	- [ ] Atlantic forest estimates

## May 26, 2025 : Jun 1, 2025

### Sunday, Jun 1, 2025

- Finalizing the export of CMIP6 past and future climate data

Remember that the upload needs to be done through a Google Cloud bucket!

For the last figure I need just to:
- check whether pastureland area is there
- make the barplots
- export the maps as image to QGIS

Another piece of data I want to include is:
- the R2 of the field data with the satellite-trained model
- the difference between terraclim and the climate variables from CMIP6
- make some plots from CMIP6 data to see if the trends are behaving as expected

#### Confirmed the smoothed-over asymptote seems to work well
There are less extremes but the distribution isn't ridiculously different. it's fine
![[000 Ana Did Science Today-27.png]]


Looks like CMIP6 and terraclim aren't terribly different:

![[000 Ana Did Science Today-28.png]]

the other predictors are in different units, so I'm just using precipitation to confirm
looks like CMIP6 varies less.

Preliminarily, it looks like terraclim or CMIP6 end up being about the same to predict biomass. Doesn't change the R2 much to use one or the other. Now using the quarter_asymptote to confirm (since the nearest neighbor is correlated and may hide some of the climate effects)

granted, there are more predictors with terraclim; now I will compare the multicollinearity of both and find if I can use both somehow.
Highly correlated feature pairs:
asymptote and mean_def :  -0.68 
asymptote and mean_nssh :  0.6 
asymptote and mean_sdsr :  -0.61 
mean_srad and mean_def :  0.66 
mean_srad and mean_sdsr :  0.89 
mean_temp and mean_aet :  0.63 
mean_temp and mean_nsat :  0.6 
mean_vpd and mean_def :  0.65 
mean_vpd and mean_nssh :  -0.61 
mean_def and mean_nssh :  -0.82 (near_surface_specific_humidity and water deficit)
mean_def and mean_sdsr :  0.64 
mean_nsat and mean_nssh :  0.63 

removing srad, pr and def from terraclim due to redundancy with CMIP6

Confirmed - with all predictors, and quarter_mature asymptote, comparing R2 came to
terraclim only: 0.23649
CMIP6 only: 0.229
both (all included): 0.25516
both (remove sdsr, nssh): 0.251314
both(remove srad, def): 0.244607

based on this, for now, I will keep all. but will ask Brian tomorrow.

But when considering the nearest mature forest, even with the higher R2, there is not really much climate (one or another appears randomly as you run it)
def, mean_srad, mean_pr, mean_aet, mean_pdsi"
[1] 0.401337
$par
        num_fires              dist 
    -6.830590e-03     -7.218997e-03 
        sur_cover              sand 
     2.232869e-02      7.320321e-03 
floodable_forests         mean_temp 
     3.731000e-03     -1.623372e-03 
       ecoreg_473        ecoreg_474 
     7.945079e-03      6.481883e-05 
       ecoreg_476        ecoreg_480 
    -8.995444e-04     -9.173549e-03 
       ecoreg_481        ecoreg_482 
    -2.997216e-03     -2.248189e-03 
       ecoreg_496        ecoreg_497 
     1.247982e-02      2.645628e-03 
       ecoreg_505        ecoreg_507 
     1.949592e-02      1.172750e-03 
       ecoreg_508        ecoreg_511 
     5.359614e-03     -1.103356e-02 
       ecoreg_518        ecoreg_529 
     9.745276e-04     -3.896401e-03 
       ecoreg_540        ecoreg_567 
     3.150532e-03     -1.506637e-03 
       ecoreg_570     topography_21 
    -1.716232e-02      2.060563e-05 
    topography_24     topography_31 
     2.623069e-04      1.740249e-04 
    topography_34     topography_41 
     1.030921e-03      1.062516e-03 
    topography_42                k0 
     1.409360e-03      3.240837e-02 
              lag 
     2.725570e+01 


So I will also need to discuss tomorrow how to include climate in future projections.

#### difference in R2 between grids

I noticed that the R2 estimated with the 10k grid is higher (0.41) than the same thing estimated with 1k grid (0.35). this is really important to check ASAP!!!!
### Saturday, May 31, 2025

- Finalizing the export of CMIP6 past and future climate data
	- Having issues with terra since R update. Trying to reinstall terra.
		- Needed to give up on renv to use terra (seems like multiple gdal versions together was getting confusing with conda)
- Confirming the average climate estimate for the years of estimated growth


Tasks for the weekend:
- Finish export of CMIP6 data, converted properly, along with terraclim
- Make figures from conversation with Fiona
- Start adding them to writing

Also realized today that 1.1 is a better theta value to fit the points in the early years - talk to Brian about how to address that. Should probably refit theta with the field data and go with that.

#### Climate
Adjusted mean = mean over the years in which we estimate regrowth to have occurred.

Realized after changing the values that the means were taken BEFORE normalization!

So that means:
- I have a dataframe with rows indicating pixels and columns for the climate in each year say aet_1985, aet_1986, ..., aet_2019
- I get the average of all of them.
- I then normalize all columns from 1985-2019 from 0-1 (lowest of all time zero, highest of all time 1) and normalize the averages from 0-1 (0 lowest average, 1 highest average)
- and then averaging the NORMALIZED VALUES - that will give a different result.

The question is how to handle the 0-1 scaling of the climatic variables that then need to be looked at one by one - how to add and average in the growth_curve function such that the scaling makes sense and the averages/sums are real values?

Okay - will discuss this with Brian on Monday. for now, moving on to making figures and writing the paper.

#### Organizing scripts

Main modelling scripts:
- R2 comparisons
	- Different data inclusions
	- Different formats (lag, intercept)
	- Different ecosystems (Amazon, Atlantic)
	- Yearly vs. mean climate (up to 2020)
	- Different asymptotes (NN, ecoreg, quarter)
	- Different methods of land use aggregation (5 yr, 15 yr, all, aggregated)
	- Saves the best model.

- R2_field
	- Gets the best model from R2_comparisons
	- Fits it to field data and gets R2.


Visualization
- 1_model_performance
- 2_lag_field
- 3_future_predictions
	- Gets the best model from R2_comparisons
	- Predicts future biomass
		- for pastureland (20% best, 20% random, all in APA) and secondary forests
	- Makes biomass barplot
	- Makes maps for visualization and exporting to GEE

Scripts are coming together and figures are starting to look good.
Tomorrow I finish writing the scripts, get the numbers, and draft the paper and methods.

### Thursday, May 29, 2025

#### Climate parameter

| Model Type        | Parameter | Climate Scale | R²        | Climatic Variables        |
| ----------------- | --------- | ------------- | --------- | ------------------------- |
| NN Asymptote      | Intercept | Fixed mean    | 0.3217656 | srad, temp, def, pdsi     |
|                   |           | Yearly        | 0.3185027 | —                         |
|                   | Lag       | Fixed mean    | 0.3722530 | srad, temp, def, pdsi     |
|                   |           | Yearly        | 0.3717537 | —                         |
| Quarter Asymptote | Intercept | Fixed mean    | 0.2048436 | —                         |
|                   |           | Adjusted mean | 0.2003852 | pdsi, srad, def, vpd      |
|                   |           | Yearly        | 0.1914865 | —                         |
|                   | Lag       | Fixed mean    | 0.2396335 | srad, aet, def, pdsi      |
|                   |           | Adjusted mean | 0.2321523 | srad, def, aet, temp, vpd |
|                   |           | Yearly        | 0.1825901 | —                         |


Means here are the fixed climatic means from 1985 to 2020.

This shows how there could be:
- some local minima due to the addition of the yearly predictors, which lowers the R2 a bit with intercept
- that this could be made worse with the fact that the lag is adding even more columns (adding age + lag columns)
- that the effect of climate predictors is proportionally smaller with NN asymptote than with quarter asymptote.

There is the possibility to introduce a fixed climatic mean as a parameter for the columns during which we expect regrowth to be actually happening.
- makes sense on why there would be confusion with the additions, as there are more years to be added up. the total sum increases with lag. The mean however should remain relatively stable


### Wednesday, May 28, 2025

#### Kei Koizumi talk

He was also minister of science - helped push forward a new law:
https://www.nsf.gov/chips

Policy toolkit - economic as well as non-economic goals considered

Wrote 10 technology focus areas and wrote methods to rethink those areas every 5 years to reexamine if the challenges targeted stay relevant throughout time

Reviews need to be built in and evaluations must be robust through time (CHIPS and science has that written in)

some people that did science and tech fellowships (that went into his office to work in national policy) were scientists by training

important to communicate in the language and format that your desired audience is used to and will hear well - 2-3 page memos tend to be good for policymakers in north america

he learned to hide social and environmental innovation behind economic innovation, to avoid political challenges from the goddamn right wing. no surprise there



### Tuesday, May 27, 2025

Trying to find out what went wrong with the new data sampling that it has lower R2 than the previous dataframe. Lesson learned for the future - check the R2 every step of the way when you clean the data to make sure nothing is getting broken!

Over the past couple of days I tried to streamline the process of 

Checked if it was:
- the grid/way it was sampled
	- same data with the different grids yielded same results
- the smoothing of nearest mature data (which looks like it can be improved)
- the source of ESA data

In the end, only age/biomass/nearest_mature already made a difference int he result, and the only variable that was significantly different was biomass. The two sources (the one I originally downloaded vs. the one now available at Earth Engine) are quite different - I remember having seen that before.

I am now re-checking it to see if that is what changed the two biomass estimates, and if that is the main difference between the two.

For the two ESA data sources, these are the distributions for the same 10k points:

![[000 Ana Did Science Today-26.png]]

The new biomass product has much higher biomass values (183) than the old biomass values (161)

And that's it - in fact, the new ESA_CCI data increases R2 by quite a bit! WIth just age, R2=0.25 with old ESA_CCI, and R2=0.33 with new ESA_CCI.

Now I'm checking to make sure nearest_mature is being gotten from the right ESA CCI data.

Oh okay - nearest_mature is gotten from the new data, so clearly using the old data with it would lead to nasty results, and vice versa.

Perfect: now checking:
- smoothing over nearest neighbor also helps (0.28 R2 with unsmoothed nearest_mature, and 0.35 with smoothed)
- whether old ESA_CCI or new ESA_CCI is best (applied properly with matching on asymptote and response): indeed new_ESA_CCI is better (R2 = 0.35 rather than 0.30)



Soon I should be able to finish all the tasks in the list and go back to writing the paper. Will hand draw the plots before I make them and add them where they should be.

- When the nearest mature forest estimates are smoothed over to avoid harsh boundaries, the R2 is also increased by about 2% (probably because they are better representatives of the real asymptote)
#### Coefficients of climatic predictors with different asymptotes

- confirmed that nearest mature has less need for climatic predictors.
[[Climate pars by asymptote]]





### Monday, May 26, 2025

Lab meeting was very helpful to draft Nature format.

First barplots were made with biomass in pastureland 
- since secondary forest biomass is low in comparison to the asymptote, there is less chance of autocorrelation (say 5% vs 95%)
- make projections with NN and without, and with and without climate change
- write asymptote submodel on ideas note

- pie chart with proportions
- bar chart with % added with each predictor with quarters and % added with NN
- type 1 model


![[000 Ana Did Science Today-25.png]]





### Weekly Goals

- [x] save coefficients of climatic factors with different asymptotes ✅ 2025-05-27
- [x] improve asymptote (check areas of "boundaries" and how to smooth them over ✅ 2025-05-23
- [x] understand how feature importance is being calculated and how that can be compared with asymptote barplot ✅ 2025-05-27
- [x] Yearly climate data ✅ 2025-05-31
	- [x] Get older history for TerraClim ✅ 2025-05-23
	- [x] Check if units are correct for CMIP6 data ✅ 2025-05-23
	- [x] Check normalization/addition into growth curve ✅ 2025-05-28
	- [x] check if different scenarios should be included in results ✅ 2025-05-31
- [ ] Final tasks
	- [ ] Different land use aggregations - show that land use doesn't work
	- [ ] Atlantic forest estimates
- [ ] Is more error found in:
	- [ ] slower areas?
	- [ ] areas of lower initial biomass?


## May 23, 2025 : May 26, 2025


### Friday, May 23, 2025

- Asymptote can be a bit harsh for areas that are very distant from mature forests - got a 3-pixel regional average to "smooth out" the borders
- Confirmed pastureland and secondary forest area estimates are legit. can calculate total estimated biomass from that

### Visualization scripts

**Good asymptote matters**
- average per quarter does worse
- average per ecoregion is okay
- NN is ideal

**Surrounding forest cover and number of fires are important for growth rate**
- feature importance plot
- separate predictors by categories and show increase in R2 by addition of each predictor

**Lag matters**
- Field data is properly fit by lag, not intercept

![[000 Ana Did Science Today-22.png]]

**Future predictions**
- Map 1 - with regrowth potential/rate
- Map 2 - total carbon by 2050 in secondary forests
- barplot with total C saved (ensure same area)
	(20% best pasture, random 20% pasture, all secondary, all pasture/secondary in protected areas)


Last few questions for Brian
- how should I handle categorical variables and yearly predictors in the AIC?
- I want to save a file compiling the parameters that are NOT included as a list - make sure that it is behaving as expected.

Writing
- only adding new predictors changes ONLY the growth rate, not the asymptote. that is an untrue asumption, and it could be interesting to find papers that explain that there is reason to expect max biomass to vary below the level of the RESOLVE ecoregions. (explain why not autocorrelation)
- the model with just the increase in variance explained by local predictors, although it captures some variation in the first years, it will settle all curves at the SAME FINAL VALUE which is just incorrect. It is fair to expect that a forest will look like its old neighbors once it's old.

## May 4, 2025 : May 23, 2025

Main goal for today is still to get the maps for the Amazon and the pastureland. getting started on Amazon-wide map, and writing points to discuss with Brian later.

Make a solid map of regrowth capacity for the entire Amazon. Pick one value per 10km since that is what shows well in the map.


Checked if AIC is performing the way it should. What seemed strange to me is that the climatic variables that are always important did not show as being some of the first picks - will confirm if the aligning of the data is right, if other data works better. AIC and feature selection seems to be working fine.

Will confirm if the script that adds climatic variables yearly is correct in the growth_curve function. it seems like no climatic predictors are being included when sur_cover is included, which could explain why we see no improvement when adding yearly climatic predictors.


### Error

Absolute error is normally distributed, but percent error is not. I guess this means that small biomasses can have larger errors in percentages (which makes sense) but the model is generally accurate.
![[000 Ana Did Science Today-24.png]]

### Talk with Sarah Kapnick

- communication needs to be done in a way to match what the person you're speaking to can understand
- more budget cuts mean less money for curiosity-driven science - need to invest around for a target outcome. keeping a balance between uncertain exploration around a target.
- there is research around what is the best way to communicate climate with people. following that research can be helpful
- most scientists don't know how to put their science out there (take it out of the bookshelf)
- people rely on people from their own community - having people within to communicate can be really helpful.
- building trust in science is important - can be a cultural thing
- solutions that make financial sense may not be backed by subsidies and structures.
- quantifying the positive results of efforts like debt for nature swaps can help keep the money coming and well spent and preventing greenwashing. She did an interview on harvard business review about it. Andy's GeoBON is helpful for that.
- making sustainable alternatives profitable. other concerns coming up, money becoming more strict for this research. there needs to be new structures and some ability for return. there needs to be 







## Apr 28, 2025 : May 4, 2025

### Thursday, May 1, 2025

#### Talk to Hannah
Smaller groups within PANGEA – depending on interest/background/research area (africa/neotropics) 

People out of the biological sciences – interdisciplinary work – may feel less included. 

Shared repository of people names and backgrounds and interests. 

Repository of resources for funding and spreadsheets 

The idea is to help people from the global south feel less intimidated. 

ESA Water Cooler Chat – themed conversations  

Office hours with later career person about the CAREER, not as much about the work they do. 

Undergrad looking at forest gain
### Wednesday, Apr 30, 2025

### Tuesday, Apr 29, 2025

Quarter average as asymptote
**![[000 Ana Did Science Today-18.png]]**
Ecoreg average as asymptote
![[000 Ana Did Science Today-16.png]]

Nearest neighbor as asymptote (same results were observed with and without 5-fold cross validation)

![[000 Ana Did Science Today-19.png]]

#### Field data
Out of the 582 measurements in Brazil, 244 come from plots measured more than once:
 2  4 10 12 28 (n measurements)
18  3 10  1  3 (n plots)

![[000 Ana Did Science Today-20.png]]


^from plots with repeated measurements

![[000 Ana Did Science Today-21.png]]
^from all plots in Brazil (red dots are averages per age)

### Weekly Goals

## Apr 21 : Apr 27, 2025

### Tuesday, Apr 22, 2025

- Organize 0_groa_field_data
	- get the values aggregated by age (mean and spread, check the plots)
	- check area of each plot and how that compares to 30m mapbiomas resolution
	- check whether the average biomass per age really is that close to the model predictions
	- check whether the predicted agbd values for each pixel are also all so much greater than the observed for all pixels
- Get table of R2 values for the paper with different included factors
- Check whether inclusion of climate history makes a difference
- Make predictions for the future
	- prepare CMIP6 data
	- select 20% pasturelands with best growth potential
	- select random 20% pasturelands
	- make predictions for 3 climate scenarios and 3 potentials (pasture1, pasture2, and secondary)
	- for those, make maps and get total values



## Apr 6 : Apr 21, 2025 

With optim_ga,

r$> ini_par
        B0       k0    theta
1  80.0000 1.000000 2.000000
2 154.8099 1.643084 1.441856
3 104.6313 1.457548 1.035528
4 129.9172 1.786601 2.950063

this was the initial parameters and this was the output

        lk           B0       k0   theta
5571.213 5.868354e-07 2.946227 4.49288


Keeping theta as 1 and moving on with the same method as before.


![[000 Ana Did Science Today-23.png]]

This is the biomass x age trends for 10 field plots in the Amazon,
measured between 2001 and 2005.



deforestation model
- presidents can change behaviors. would that change the relative probability of deforestation?

rates are different in different places

make regrowth potential map
- everything that is currently pasture
- everything that is pasture near a mature forest

top 20% percentile of regrowth potential and turns that to forest
vs 20 random %, what is the difference in outcome?

point out in discussion to biodiversity

what about future economic scenarios?
- what if the demand for beef drops by 30%?

- catherine potvin has looked at places good for agroforestry - considering slope and such.

check whether some of the young forests are being missed by mapbiomas 

write down future ideas
- unified biomass product, and unified age product?




% all results with theta = 1 and optim gm
% fit secondarily with the field data
% get R2 with predicted values for field plots
% climate history and future projections

can't say yet that it is associated with faster regrowth because I have not added information on the direction of the parameter. Showing that the parameter is strongly positive could be an interesting addition

do a quick t-test with few points just to see if there is a difference between biomass per age inside and outside protected areas and indigenous areas



https://pgss.mcgill.ca/en/pgss-travel-grants
GIC grant





#### David Vasseur - Yale University
Tried to understand how population dynamics in temperature change would depend on temperature acclimation. They did a cool experiment with green algae acclimated at different temperatures to see if they can predict the growth rates based on temperature. There usually is a right-skewed distribution in temperature vs resource relationships. That distribution may be due to a gaussian curve of energy obtained subtracting an exponentially increasing metabolic cost curve.

Under limited resources, the curves narrow and shift to colder temperatures. I wonder why.

If resource availability changes with temperature, that could explain shifts in the curve due to acclimation. Uptake < assimilation of resources depends on temperature.

- How to connect thermal performance curves to a population-dynamics-based assessment of extinction risk?

Population models assume constant density-dependence (carrying capacity = K), but K changes with temperature. It follows a trajectory that matches that of the growth rate (unimodal, right-skewed), with the same x-intercepts.

![[000 Ana Did Science Today-15.png]]


This work can help estimate at which values, given acclimated temperature, where are the boundaries where temperature change may bring certain extinction, likely extinction, or unlikely extinction.

Really cool job at predicting the boundary within temperatures where populations of paramecium would go extinct and where they would persist. They make theoretical models, and then experiments in labs for testing their models.

I wonder where would this work go next. One is what happens at higher temperatures, where they don't have data for yet.





[[Guillaume Blanchet talk]]




## Mar 24, 2025 : Apr 6, 2025

### Friday, Mar 28, 2025

[[Elsa Ordway Talk]]

### Tuesday, Mar 25, 2025

![[000 Ana Did Science Today-14.png]]

r$> calc_r2(norm_data, baseline_pred)
[1] 0.2733325

Running the same thing with age normalized (top) or unnormalized (bottom) leads to wildly
different results, although with similar R2 values. One result is much more realistic than the other.

This could be due to the initial parameters for theta, B0, and k0, which are the same for both cases
during forward selection. Optim + genetic algorithm could be the solution to better search the parameter
space with varying initial parameters.


With the same initial parameters, if the equation is run again, we get wildly different responses as long as age is unnormalized.


![[000 Ana Did Science Today-13.png]]

When age is normalized, with the same initial parameters, we get consistent results

![[000 Ana Did Science Today-12.png]]

To be more robust, I will:

- Run the model ten times and get the average and sd for each parameter
- run it with optim_GA to avoid local minima



### Monday, Mar 24, 2025
Future planning:
- future scenarios given land use changes
- the model fit for the amazon - how well does it fit the atlantic forest?
	- mention the atlantic forest to understand the effect of land use (quick mention in methods/results) in SI



### Weekly Goals



## Mar 17, 2025 : Mar 23, 2025

### Weekly Review

### Tasks

**Data Analysis**
- [ ] Check results with nearest neighbor asymptote
	- [ ] Finish R squared table
	- [ ] Regrowth plot with field data with extrapolation to asymptote
- [ ] Redo XGBoost training
- [x] Finish feature importance calculation ✅ 2025-03-31
	- [x] Feature Importance Barplots ✅ 2025-03-31
- [ ] Check if yearly climate improves predictions
- [ ] Predict future carbon accumulation potential
	- [ ] Make forecast map
- [ ] Test the outcome with optim-GA
- [ ] Amazon-wide training

**Visualization**
- [x] Conceptual diagram / graphical abstract ✅ 2025-03-20
- [ ] Update data table
- [ ] Visual methods flowchart?

### Sunday,  Mar 23, 2025
### Saturday, Mar 22, 2025

### Friday, Mar 21, 2025

#### Meeting with Jeff and Brian

- Do we need someone specialized in biomass data?
- We can think of a timeline. In May I can start the comparisons with the data that already exists.

Could we restore forest age from tree coring? So we have a benchmark of how old these trees are?


### Thursday, Mar 20, 2025
Got feedback and help on writing today.

Noticed the value of the parameters were depending on the number of rows sampled from the dataframe. I am unsure what leads to the samples that make the best predictions.

Noticed that with B0, the dataframe samples that lead to wildly different lag estimates have consistent B0 estimates.

Something about the way that the normalized age data reacts to lag causes wildly different results with slightly different initial conditions. Probably local minima with the lag. To try and fix that, I will look into the way the normalized age is getting fit with the lag.

I wonder if adding the lag to age as a direct value and normalizing it afterwards would be a good idea.

trying to normalize just the lag in the growth curve function fixed the wild variation, but is way underestimating the lag when the range of normalization isn't realistic anymore. We should constrain lag values to a max value and normalize in a range from 1 to 35+max value. When doing that is still oscillates, but much less (between 1.7 and 3.11). Still need to think more about it and constrain the local minima with proper normalization.



With the normalization like this, and lag constrained only as positive on run_optim:

```r
age <- data[["age"]]

age <- (age - 1)/(65-1)

  

if ("lag" %in% names(pars)) {

pars[["B0"]] <- 0

age <- age + lag

age <- pmin(age, 1)

}

if (length(non_clim_pars) > 0) {

k <- (k + rowSums(sapply(non_clim_pars, function(par) {

pars[[par]] * data[[par]]

}, simplify = TRUE))) * (age)

}
```

![[000 Ana Did Science Today-11.png]]

I expected that to not be just right, BUT what I thought was interesting is how now the predicted/no lag curve is fitting better the observed biomass in early and late years in comparison to what had been seen before on [[000 Ana Did Science Today#Saturday, Mar 15, 2025]].

Tomorrow, I will clean up this script and send it to Brian for help.

-------

Notice that num_fires decreases with secondary forest age. still, that was not flagged as multicollinear, since age did not explain enough variation in fires

![[000 Ana Did Science Today-10.png]]


![[000 Ana Did Science Today-9.png]]


### Wednesday, Mar 19, 2025

[[Susanna Hecht Talk]]


![[Results Mar 19th 2025.excalidraw]]

### Tuesday, Mar 18, 2025

Finished writing paper and abstract in classic format. Later start rewriting abstract in Nature format.

Realized it could be an interesting argument to show how this highlights the importance of secondary forests AND mature forests for forest regrowth.
### Monday, Mar 17, 2025

Title idea: Predicting fine-scale forest regrowth in a fragmented, burned Amazon



## Mar 10 : Mar 16 2025

### Weekly Review

Finished looking over the modelling code, and it all looks okay. Small issues can be fixed (verifying normalization, constraining lag to make sure results are consistent and avoid local minima).
It is important to make sure writing is happening in parallel with the code verification. Now everything looks right - I can finish writing, submit, and work on commenting the code/making it publishable later.

### Tasks
**Writing**
- [x] Send abstract to writing class ✅ 2025-03-19
- [x] Send paper to Fiona lab ✅ 2025-03-19

### Sunday, Mar 16, 2025

Finishing current iteration of the paper, taking into account feedback and content from the writing class. Submitting abstract to writing class this week, and listing tasks for the week (final data confirmation and visualization)
### Saturday, Mar 15, 2025  

Went over notes from the writing class and started transitioning from working only on coding to working on writing again.

![[results_march_15.excalidraw]]


**Regionality of asymptote matters**
in the Amazon, the nearest mature biomass is a much better predictor than average biomass per ecoregion, which is much better than the average biomass per climatic region (quarter)

![[000 Ana Did Science Today-8.png]]

![[000 Ana Did Science Today-3.png]]


![](https://i.imgur.com/PRYFa35.png)

![|720x376](https://i.imgur.com/rKstY4h.png)

# Feb 2025

![|605x318](https://i.imgur.com/H33eMuH.png)
![](https://i.imgur.com/i7TERKX.jpeg)
![|720x375](https://i.imgur.com/mx5Pzdw.png)
![](https://i.imgur.com/PntbO3q.jpeg)
![](https://i.imgur.com/fYGK61Y.png)
![](https://i.imgur.com/JhBuP35.png)


## Meeting with Brian and Jeff Cardille

pick a couple places in EE to visualize how old the regrowth really is

a rule with three algorithms could be useful - we could have confidence over the age of regrowth depending on how many algorithms agree

  

time lag could not be the same for all areas - we could have a time lag map

  

data from disturbed areas from erika berenger - or catherine potvin? - could be useful for disturbance estimates


- consider skewness of data
- consider nearest mature as it was
- consider whether precipitation predictions are good with TerraClim
- remove planted data (check heinrich)

- compare delay periods
- overlay my model with the old ones 
- run the model by region
- add susan's data
- forecast into the future/different climate trajectories and fire projections (maybe, although they're bad)


Fix mature forest asymptote.
- it may be best to scale it to match the average biomass of all mature forests
- it could still explain better even if the biomass is lower because the time horizon is shorter

Plot the difference between the lagged model and the same curve forced through zero

What about pixels with surrounding areas that are dominated by some type of agriculture?




Asymptote
- fit or average for the entire region
- average for 4 region
- average for ecoregion
- nearest neighbor



# Nov 2024 - Jan 2025
- [x] Go through Fiona's edits ✅ 2024-12-29
- [x] Send committee form ✅ 2024-12-29
- [ ] Get running on GIC-Green and contact Tim
- [ ] Contact collaborators in Brazil
- [ ] Contact Jacob Slusser
- [ ] Falar com [[Costa, Flávia R. C.|Costa, Flavia]] - ask about evapotranspiration in the Amazon. If that doesn't work, talk to Sara Knox through Fiona.
 - [x] Save data sources: ✅ 2025-03-15



## AGU


**GEDI and Biomass Estimation**

- **GEDI Errors in Savannas**: Large errors (50-100%) in areas with <60 mgC/ha.
- **Wessels et al. (New GEDI Footprint Level Biomass Models)**:
    - Developed models for estimating biomass in GEDI footprints that coincide with airborne lidar data.
    - Random Forest showed strong performance.
    - **Question for Application to Agua Salud**: How much of this can be done with Agua Salud data?

**James Kellner (Updated GEDI Models)**

- **GEDI Aboveground Biomass Density Release-3**:
    - Seeking plot-level and airborne lidar data to improve coverage in underrepresented regions.
    - **Question**: How can secondary forests be better covered?
    - **Specific Interest**: Deciduous broadleaf forests of the tropics (e.g., Caatinga) are not yet included.

**Biomass Discrepancies and Carbon Accumulation**

- **Lei Ma**: Discussed future projections of carbon accumulation.
- **Lin Xiong**: Hybrid approach with ICESat-2 and GEDI.
    - **Observation**: ICESat-2 is more useful for filling gaps in boreal forests, while GEDI performs better in the tropics.


**Forest Resilience and Temporal Autocorrelation**

- **TAC - Scheffer et al. (2012)**:
    - Temporal autocorrelation (lag-1) as a measure of forest resilience.
    - Can be calculated using Landsat data.

**Other Contacts and Interests**

- **Evan Fricke ([evancfricke@gmail.com](mailto:evancfricke@gmail.com))**:
    - Recovery of soil carbon after biomass.
    - Interest in palm species flexibility to disturbance.
- **Cesar Terrer**: Recovery of soil carbon.
- **Armando Rodriguez Montellano** (armando.rodriguez.montellano@gmail.com).
	- MapBiomas Bolivia
- **Pamela Templer & Gillian Bowser**
    - potential follow-up for future collaboration
- **Bienvenu Amani & Bruno Herault**
    - Lessons from regional approaches
- [[Alemu Gonsamo]]
- **Elsa (Forest Regrowth)**: Specific details to be added later.
- **Marcos Longo**: Relevant contributions to be clarified.
- **White Paper (Table 6)**: Further details on white paper, and look into Avuelo project
- **Jianing Fang ([jf3423@columbia.edu](mailto:jf3423@columbia.edu))**



**Modeling and Methods**

- **Noise Addition to Models**: Consideration of adding noise to equations.
- **Neural Networks in Hybrid Models**:
    - Use of automatic differentiation in hybrid modeling approaches.



## Nov 17 : Dec - Panama

Ylana Rodrigues
- ela fala muito do trabalho do SUS, e do investimento ao apoio logístico. 
![](https://i.imgur.com/u2ZY2nm.png)

Catarina Jakovac e Nathalia Nascimento
- acredita que créditos de carbono e de biodiversidade podem ser bons incentivos para a conservação.
	- ela menciona créditos para a implantação de sistemas agroflorestais, mas que deve também haver créditos para restauração não-produtiva e seguros para incentivar a restauração.
- a maioria das florestas secundárias é cortada com menos de 10 anos
Parece que o mercado de crédito de carbono ainda é visto como uma possibilidade sólida mas que não é explorado em detalhe ainda.



Pedro, Renato e Marcos - não sei quem são, mas falam mais de financiamento. Mencionam os climate bonds que financiam muito ao mesmo tempo.
Disseram que o mercado de créditos de carbono está quase falido - não sei bem porque?
- o retorno não é alto o suficiente pra justificar o investimento arriscado de muitos. daí a importancia do BNDES.

Gostaria de saber quais são as questões mais urgentes que o meio acadêmico deve resolver para planejar o financiamento da restauração, como o cálculo do valor econômico dos serviços ecossistêmicos. E se a fundação do AmIT vai priorizar estas questões

Gostaria de saber mais sobre os climate bonds - de onde vem o financiamento, como é tão abundante, e seria uma alternativa mais promissora que o mercado de carbono neste momento?

Marina Hirota calculou quando da chuva que vem ao sul/sudeste vem de terras indígenas.

Plan on asking mcgill for financing to go to Belém from November 10-21st, 2025.

[[Meeting with Jeff Hall and Agua Salud Visit]]
Ask Jeff:
- land use history before regrowth
- whether paja canalera was widespread, and whether that may be a confounding variable that may affect the Amazon comparison

## Nov 01 : 17 - Pre-travel prep
- [x] make poster ✅ 2024-11-15
- [x] prepare data and text for Panama ✅ 2024-11-15
- [x] contact Carmen ✅ 2024-11-08

### Committee Meeting
Main outcome was contact with [[Potvin, Catherine]] and the participatory mapping data. This seems to offer information on land use history through observation.

# Oct 2024
## Oct 21 : 28 - Weekly Tasks
- [x] Write methods ✅ 2024-11-08
- [x] make presentation for committee meeting ✅ 2024-11-05
- [x] write committee meeting report ✅ 2024-11-07
- [x] register for AGU with Fiona ✅ 2024-11-05

## 26/10, Saturday - Presentation and Poster

on the top it's the Atlantic Forest and in the bottom it's the Amazon. The land use types across both are too different to be compared:
![](https://i.imgur.com/AnxMu0o.png)

Noticed the size of mining areas. Probably not worth incorporating as a predictor, but could keep in mind for the future.

## 24/10, Thursday - Finishing code

- Noted how the *distribution of ages makes a big difference for XGBoost results* more than for the process-based model. The aggregated_data with only 5yrs of history, with more evenly distributed ages, had much higher r-squared values than the same dataset with 15 years of history and less evenly distributed ages. Even the aggregated data with no age restriction (same age range), when compared, had much higher r-squared values when it was sampled such that there were more evenly distributed ages. The same dataset ended up having lower r-squared values when the comparison was made with the process-based model.
- New *MAPBIOMAS collection 9* being implemented, going to check the results with it
- normalizing with means and standard deviations implemented, as well as *new cross-validation method* that Brian mentioned (getting the predicted values at each fold and comparing it all at the end). Not much was changed in the r-squared values, but it is better methods.
	- Note that Brian recommended not to stratify sample for different predictors to not overestimate their importance. Adding more rows is preferable, or just removing rare cases.
	- Ran XGBoost again without stratifying and the results were comparable. The only cleaning done was removing rare categories.
- process-based model results with EU data and no land use history were comparable than those with mapbiomas data and land use history.


## 21/10, Monday - Wrapping up model
- spent the weekend double checking the results.
- [x] write summary for workshop ✅ 2024-10-21

Results normalizing all data at once:

![](https://i.imgur.com/b8s2ows.png)

![](https://i.imgur.com/SEDeRwk.png)



- [x] Email Jeff again about algorithm ✅ 2024-10-16

- [x] Talk to Gabriela for mining project ✅ 2024-10-16
- [x] Email guests ✅ 2024-10-17
- [x] Assign tasks to Katie for port project ✅ 2024-10-16
- [x] Check whoever in the ministry of environment we talked to. Consider institutional support from STRI. ✅ 2024-10-15
- [x] ask jeff hall for agua salud data ✅ 2024-10-16
- [x] write down expenses to claim with Brian ✅ 2024-10-16
- [x] set up github 2FA ✅ 2024-10-16




## 17/10, Thursday - Coding and writing

A lot of the past few days has been spent writing methods and planning tasks.

![](https://i.imgur.com/DIhqNDk.png)
There are very few pixels in the Amazon that don't have pastureland as their last observed land use.

I am removing last_LU since through multicollinearity it correlated strongly with number of years under each land use type.
![](https://i.imgur.com/KC2W9cv.png)
This is after sampling. There data is not evenly distributed - can this cause issues?



## Modelling
- Incorporate new variables:
- [x] Slope ✅ 2024-10-13
- [x] [TMF ages](https://forobs.jrc.ec.europa.eu/TMF) ✅ 2024-10-13
- [x] [[SoilGrids]] ✅ 2024-10-13
- [x] Remove forests that burned after regrowth ✅ 2024-10-13
- [x] Investigate low impact of cwd on Amazon ✅ 2024-10-13

## Work Management
- [x] Apply to GMA ✅ 2024-09-18
- [x] Apply for conference funding: ✅ 2024-09-18

## 13/10, Sun - Weekly Review

NLL does slightly better than NLS.

Correlation heatmap for mapbiomas data:
![](https://i.imgur.com/LA91XtX.png)
Correlation heatmap for EU data:
![](https://i.imgur.com/GTRtsDo.png)



![](https://i.imgur.com/8MJ7fhR.png)




## 12/10, Sat - writing down methods


### Methods flowchart for modelling, step by step
I am realizing there are too many combinations to try all at once. the combinations grow really quickly. It is best to try one at a time, and see how they behave - register the results, and later find something ultimately better.

right now the options are:

- all different functional forms
- all different parameter inclusions
- 3 biomes
- 2 fitting methods (nll and nls)
- 4 intervals
	- for 3 intervals, hard_cut or selected ranges
- aggregated or non-aggregated data
- with and without integrating through climate history


## 08/10, Tue - Wrapping up

taking the day to write current conclusions and coming plans.
For the model:
- try STAN
- try checking the effect of the predictors in the intercept
- finish implementing other data sources
- finish commenting code/finishing R testing ground

## 07/10, Mon - Wrapping up

Sent the GMA and am wrapping up coding.
Need to send off emails to the PRISM guests.

## 03/10, Thu - Coding

I'm realizing that this dataset shows a lot of the forests as disturbed 

It does not seem to be an issue to resample to 1000m - that is just a reaggregation to 1km, and that is only used to determine the nearest asymptote, so that makes sense.
In order to determine propagule pressure, nearest surrounding cover or gaussian kernel makes more sense.


![](https://i.imgur.com/4blI7cC.png)


## 02/10, Wed - Coding

In the beginning of the day, I want to run the model with just ages considering linear, random forest, and optim, with the new data, for the Amazon only.

In the rest of the day, I organize the writing/thinking, register what has been done and found so far, and clean up the code.

compare performance of celso vs mapbiomas - choose whether to do that for 2018 or 2020

check whether mature forest edge needs to be considered in this new dataset where disturbances are pointed out

get number of years of disturbance and deforestation before regrowth

Brian's delays make sense, but another thing I want to do this week is to think of how to implement different functional forms depending on what I observe with the data. Beginning slowly.

also SLOPE and mapbiomas fire/FRP while we're at it!

EU ages:
![](https://i.imgur.com/X7M3VPC.png)
MAPBIOMAS ages:
![](https://i.imgur.com/SpeHRiO.png)
Celso ages:
![](https://i.imgur.com/KZuXdyh.png)
![](https://i.imgur.com/pRgr5vo.png)
![](https://i.imgur.com/l50rvEE.png)
EU distributions:
![](https://i.imgur.com/tDY5Ti8.png)
![](https://i.imgur.com/tSOcQov.png)




# Sept 2024

## Main results

R-squared values with linear models were quite high, reaching around 40%. Optim results were also acceptable, around the 30s, but less predictive than linear models, indicating issues with the functional form.
[](https://i.imgur.com/R58jpAt.png)
[](https://i.imgur.com/lWqcy7M.png)
[](https://i.imgur.com/7I2XwPt.png)
[](https://i.imgur.com/xvNKdZt.png)
[](https://i.imgur.com/LQvQp0q.png)

Decided to check data distributions and found that mean biomass for 1 year old forests is around 100 tons per hectare. That shows that Landsat has a hard time detecting forests that are less dense than that and those are the early years that we are missing from the analysis.

![](https://i.imgur.com/6gnuCXv.png)
![](https://i.imgur.com/cLeBiBp.png)


![](https://i.imgur.com/h6Ry1Hu.png)

Interestingly, I noticed that the intercept/asymptote also changes with each predictor given. They have more of an effect on the overall shift of the growth curve than the rate itself:

![](https://i.imgur.com/d6OIXJ4.png)
![](https://i.imgur.com/4Pcc6cv.png)
![](https://i.imgur.com/Mv3VlK8.png)

It is noticeable that the intercept is not the beginning of the growth curve, but the middle onward. This can be fit through a lag term, in which case:$$ AGB = A \cdot \left( 1 - e^{-k(t + \text{lag})} \right)^{\tau} $$ Where A = biomass of the nearest mature forest, t = age, $$ k = c_{1} \cdot \text{par}_{1} + c_{2} \cdot \text{par}_{2} + \dots + c_{n} \cdot \text{par}_{n} $$ and $$ \text{lag} \sim \mathcal{N}(\mu_{\text{lag}}, \sigma_{\text{lag}}) $$
In this functional form, normalizing age should not matter, but I will compare both just in case.

However, this may also be written where $A = c_{1} \cdot \text{par}_{1} + c_{2} \cdot \text{par}_{2} + \dots + c_{n} \cdot \text{par}_{n}$ (including nearest mature forest) and k is a fit parameter. This would assume the growth rate is independent of the other parameters, and only asymptote depends on it.

Alternatively,
	$$A = c_{1} \cdot \text{par}_{1} + c_{2} \cdot \text{par}_{2} + \dots + c_{n} \cdot \text{par}_{n}$$
and
$$ k = c'_{1} \cdot \text{par}_{1} + c'_{2} \cdot \text{par}_{2} + \dots + c'_{n} \cdot \text{par}_{n} $$
Fitting the same parameters as affecting growth rate and asymptote simultaneously, with different coefficients.

The rate seems to only change with age. Biomass of the nearest mature forests also depends with all those predictors, meaning that they will affect the asymptote indirectly when A = nearest_mature_biomass.

I would have assumed that there is some effect of all other predictors on nearest forest biomass, but thought the effect seen by num_fires_before_regrowth would be completely independent to nearest mature forest. However, even though there is no significant correlation shown in the multicollinearity test:

![](https://i.imgur.com/c9CtpVP.png)

Other predictors do relate to nearest_mature_forest, probably since they indicate some level of disturbance or other indirect effect of human activity, or that human activity tends to happen in less dense environments.

This leads me to believe that nearest_mature_biomass may be enough to describe the asymptote, but it may be worth confirming.

### Comparing average biomass
Comparing the average biomass of the nearest mature forest to the average biomass of the oldest secondary forests, it shows that the nearest mature biomass seems like an acceptable asymptote.

![](https://i.imgur.com/baMXp8r.png)


![](https://i.imgur.com/msv5Ink.png)

### Future tests
- Predict biomass of mature forests based on environmental predictors is a separate test that can also be done to find out whether that would make a better asymptote. Potentially a xgboost submodel would be helpful here.
- the relationships between the predictors may not be linear - this can be investigated through:
	- partial dependence plots
	- residual plots


Julie Major mentioned:\
- Panama has more soil variability - that could lead to different predictive power of soil variables in Brazil vs Panama.
- cabeças de gado por hectare e pasto manejado ou pasto nativo.



## 30/09, Mon - Writing and coding
- Ask Fiona about applying to PGSS Travel Awards
Correlation for age_mapbiomas and age_eu is 0.41 in the atlantic rainforest and 0.66 in the amazon
R squared is 2x better in the atlantic forest (2.5 - 5%) and about same in the amazon (3.7 - 6%)

So I think the next steps are to accept the high intercept, contact jeff cardille about the algorithm, and think of modelling without land use but with fire for Brazil and Panama. Incorporate the delay term Brian mentioned and see how that does, and then consider other predictors as intercepts by looking at the data and thinking carefully about it.

This is also the time to stop and look at all the screenshots and write a small report to update Fiona.

## 27/09, Fri - Writing and planning

Main tasks:
- Organize tasks per chapter
- Read Isabella's FRQNT
- Write PRISM blurb and send it out
- Write on chapter 1 - get Fiona's edits


## 23/09, Mon - Meeting with Julie Major

tempo de manejo - tempo sob banana por exemplo é bem diferente do tempo para 

latosolo do brasil não retém nada - potássio, cálcio, tudo muda.
porcentagem de materia organica.

o panamá tem mais variabilidade nos tipos de solo e são solos mais férteis. o panamá tem solos muito recentes e curtos, o solo brasileiro é profundo e antigo. os cátios são 

muito oxido de ferro e aluminio, solos mais ácidos na amazonia.

o solo panamenho tem mais variabilidade de solos.

ph,
areia, mineralogia, dados de solo. textura. 

cabeças de gado por hectare e pasto manejado ou pasto nativo.


## 17/09, Tue - modelling, task planning and writing

I have made good progress in modelling. Now I should write down the formulas and think of how the paper is going to go given what I have right now.

Initial (Non-tuned) Results:
Cross-validation R2: 0.117 (±0.019)
Unseen data R2: 0.138

Random Forest Results:
Cross-validation R2: 0.332 (±0.018)
Unseen data R2: 0.318

Feature Importance:
                  feature  importance      std
                      cwd    0.366600 0.023969
           nearest_mature    0.156924 0.007927
                      age    0.121189 0.010427
                sur_cover    0.117791 0.010898
              lulc_sum_15    0.031879 0.004525
              lulc_sum_21    0.030922 0.004459
              lulc_sum_41    0.008952 0.001913
num_fires_before_regrowth    0.006607 0.001667
              lulc_sum_39    0.004586 0.001644


Linear Regression Results:
Cross-validation R2: 0.190 (±0.036)
Unseen data R2: 0.209

Feature Importance:
                  feature  importance      std
                      cwd    0.151801 0.010817
                      age    0.062219 0.006214
                sur_cover    0.038454 0.006047
           nearest_mature    0.017647 0.002808
              lulc_sum_41    0.005496 0.001666
              lulc_sum_15    0.004324 0.001378
              lulc_sum_39    0.003063 0.001314
num_fires_before_regrowth    0.002785 0.001420
              lulc_sum_21    0.000463 0.000195

XGBoost Results:
Cross-validation R2: 0.309 (±0.025)
Unseen data R2: 0.307

Feature Importance:
                  feature  importance      std
                      cwd    0.308156 0.021909
           nearest_mature    0.145135 0.009349
                      age    0.132427 0.006648
                sur_cover    0.098023 0.008758
              lulc_sum_15    0.032115 0.006971
              lulc_sum_21    0.016699 0.005783
              lulc_sum_41    0.012113 0.002658
              lulc_sum_39    0.008167 0.001967
num_fires_before_regrowth    0.002006 0.001960



## 14/09, Sat - Task planning and finishing retreat plans
Consider joining beeminder to motivate you to have morning work sessions and to work out in the morning.
Organize the tasks better. Consider coding progress and rewrite coding goals.

## 13/09, Fri - Task planning
Since writing was done earlier in the week, today we code.

Spent also some time doing housework and thinking of the model conceptually. Hardcore coding will be done again on Sunday.

lulc_sum_40 is too few points right now

Realizing that there may have been something wrong with the way the later dataframes were exported, with my method of trying to avoid spatial autocorrelation. I am going to confirm and run again the scripts, clean everything from beginning to end.

Concerns for now - going through with the code. Going to write the methods down to discuss with Brian.

## 12/09, Thu - Coding

Meetings went well. Nothing else is urgent so I can code.

It looks like due to data leakage, the normalization should be done within each testing/training group. Since I found that out when rewriting the code in Python, I am leaving the original code for a bit and will focus on writing the Python section.

I am starting with only one set of parameters and will build on that as the code is shown to be robust.

Email Brian to speak to Catalina about speaking to Andres and CIAM.
no monday morning, friday morning.
Undergrads to get data. Report back what they CAN't find - who are they talking to, and where are they getting it.



## 11/09, Wed - Multicollinearity and PCA for soil and ecoregion
After testing for multicollinearity and running for the main optimizers, I am also trying out [theseus](https://sites.google.com/view/theseus-ai/), Hossein's recommendation.



                               GVIF Df GVIF^(1/(2*Df))
indig                      1.047234  1        1.023344
lulc_sum_15                2.685540  1        1.638762
lulc_sum_21                3.002503  1        1.732773
lulc_sum_39                1.144176  1        1.069662
lulc_sum_40                1.047488  1        1.023469
lulc_sum_41                1.291870  1        1.136605
lulc_sum_46                1.050510  1        1.024944
lulc_sum_9                 1.876912  1        1.370005
num_fires_after_regrowth   2.076377  1        1.440964
num_fires_before_regrowth  4.512407  1        2.124243
sur_cover                  1.219305  1        1.104221
ts_fire_after_regrowth     2.070698  1        1.438992
ts_fire_before_regrowth    4.431991  1        2.105230
ecoreg                    50.929251  4        1.634447
soil                      29.095926  7        1.272212
cwd                       11.069060  1        3.327020
mean_prec                  4.796260  1        2.190036
mean_si                    7.784058  1        2.789993
age                        3.372658  1        1.836480
nearest_mature             1.523663  1        1.234368

I am removing num_fires_after_regrowth (I believe it may be related to age and num_fires_before_regrowth)

also checking the effect of cwd, mean_prec, mean_si

With cwd, mean_prec, mean_si in a PCA:
![](https://i.imgur.com/6K4KoCX.png)



![](https://i.imgur.com/TCWOLpE.png)
![](https://i.imgur.com/ly5nP8M.png)

Since I don't know the effects of introducing new continuous variables from the PCA into optim, I am going on removing ecoregion and soil and seeing how it behaves with the bare minimum.

                    indig               lulc_sum_15               lulc_sum_21 
                 1.030280                  2.622587                  2.914899 
              lulc_sum_39               lulc_sum_40               lulc_sum_41 
                 1.118340                  1.047743                  1.254247 
              lulc_sum_46               lulc_sum_48                lulc_sum_9 
                 1.037590                  1.016834                  1.819965 
num_fires_before_regrowth                    protec                 sur_cover 
                 4.343726                  1.066350                  1.148549 
  ts_fire_before_regrowth                       cwd                   mean_si 
                 4.282326                  4.387833                  3.939459 
                      age            nearest_mature 
                 3.268504                  1.397458 
             
9 and 21 are correlated land use types.

Checked for multicollinearity, included mature_forest, and the issue is the same.

Now trying fitting with python. Leave the code messy - clean it later.
pars_fit <- c("age", "nearest_mature", "lulc_sum_21", "lulc_sum_15", "lulc_sum_39", "lulc_sum_40", "lulc_sum_41", "num_fires_before_regrowth", "protec", "sur_cover","cwd", "nearest_mature")


## 10/09, Tue - Writing
- Writing
- Committee Meeting
- GMA application
I would like to organize my tasks, but I will leave that for the weekend. Today I finish writing and applications so I can move on to the code.

TAship still needs to be decided.

Considering focusmate sessions early in the morning?

After writing, I decided to start with multicollinearity.

## 09/09, Mon - Writing
I am realizing that today I don't have time to plan all my tasks again. I am letting them sit here until tomorrow while I finish today
- writing Panama summary
- writing article key sentences
- testing for multicollinearity

Change of plans - will code tomorrow. today we finish first iteration of writing and GMA application.

- [x] Call Analida and Gabriela ✅ 2024-09-17
- [x] Schedule committee meeting ✅ 2024-09-10

## 07/09, Sat - Wrapping up everything

Today I am taking stuff out of my mind so I can focus on coding and writing. Working on bureaucracies in general and planning.

## 06/09, Fri - Writing

Planning week and other logistic work should be done tomorrow.

Today I am finishing the Panama writing and will work more on chapter 1 writing.
- actually, it takes a lot of formatting to work on the workshop planning. I'll do that tomorrow with my desk. For now I focus on writing my storyline for chapter 1.


## 05/09, Thu - PRISM and modelling

- Asymptote is affecting the growth rate. What happens if I include it in the rate as well?
I closed off my participation at the port stuff for today, and reached out to some people about the mining project. I will close off the planning for Panama trip, as well as my participation in the workshop, between today and tomorrow.

Conclusions so far:
- gap between optim and LM is largest in atlantic forest than amazon
- R squared values are largest for 5 years and lowest for all

So for initial testing and comparison across optim, lm and rf, I will choose **atlantic forest, all, all_continuous_mean_clim or all_mean clim.**

### TAship no Panamá
10 de fevereiro - 2 de março (Ariel Espino e Nicolas Kosoy)
Carnaval, outro curso (3 semanas livres) - ver o custo do voo
24 março - 13 abril (Ariel Espino e Nicolas Kosoy)

Dormitório Bela Vista - Avenida Balboa. Cama King Size e banheiro
- escritório

Plano de manejo de bacia de Santa Fe
Agua Dulce (outro mar) Foz do Rio Santa Fé

Próxima semana - contatar Nicolas Kosoy

## 04/09, Wed - Coding chapter 1
I have decided to do the larger weekly management on Friday and saturday. For today, I will focus on coding.
I am comparing the effect of random forest with optim. I will run random forest with each predictor, one by one, to see how it behaves, and do the same with optim.
So now that R is done and working fine, I am going to focus on the python code:

### Task list - to do with ONLY ONE dataframe and ONLY ONE combination
- [x] Check for multicolinearity / check data ✅ 2024-09-17
- [x] Compare Scipy Nelder-Mead with Optim ✅ 2024-09-17
- [x] Hyperparameter tuning (sciopt bayesian optimization) ✅ 2024-09-17
- [x] Check results with MSE instead of r squared. ✅ 2024-09-17
- [x] Check the response curve with random forest as predictors are added. ✅ 2024-09-17
- [x] Xboost ✅ 2024-09-17
- [x] Create holdout set to test everything. ✅ 2024-09-17
- [x] To check for overfitting, use learning curves - see how performance improves with sample size. ✅ 2024-09-17

For now, as long as we are only comparing methods, stick with 10-year, Amazon.

Note: can build confidence values by running the model multiple times for each pixel and seeing how the results differ. That's probably how they did SD for CCI Biomass?


## 03/09, Tue - Random forest and wrapping up Optim

response curve - investigate with random forest by adding one by one. Use the results of random forest to compare with optim
MCMC with stan
hyperparameter tuning
MSE instead of r squared may be a better metric.

How well does the atlantic forest predict the amazon?
For MCMC, running more than 1000 for chain length is often unnecessary.

tommy laguardia - what carmen mentioned, the place where they have aerial photography to help land use classification.

multicollinearity
### Writing/storytelling thinking
- consider different land use change scenarios - how do land use projection scenarios look like, and how can we answer things.
- active vs passive reforestation - cost of regrowth
- "where should you put your money for maximum carbon bucks?"

- [x] Schedule committee meeting - talk to Catherine about land use classification ✅ 2024-09-10
# Aug 2024
## 30/08, Fri - WEEKLY REVIEW

### Coding
I have realized that the mismatch between the lm and optim outputs were largely due to:
- correlations between variables - mature_forest_years was very related to ages, and number of fires before anthro with number of fires before regrowth, and so on
- and there were columns that were empty, for the rarer ecoregion types and soil types.
I have fixed that by removing types that are too rare. Removing rare ecoregions and soil types makes such that amaz, both and atla have slightly different nrow values, but I do not think that is a problem. Think about that a bit more next week.
Another concern now is spatial autocorrelation. I could select only one point per 1km area - confirming that with GEE.

### Goals - Other
- [x] [[000 Chapter 2 - Predicting Regrowth in Panama]] Write short summary of project for workshop ✅ 2024-09-09
- [x] Contact Gabriela and see if she knows anyone that would be interested in the project ✅ 2024-09-06
- [x] Finish retreat prep ✅ 2024-09-09

### Goals - Coding
- [x] Look over climatic variables with Fiona ✅ 2024-09-04
- [x] Look over pantanal/cerrado with Fiona ✅ 2024-09-04
- [ ] Incorporate Jeff's ages from his model
- [ ] Add slope
- [x] Check random forest outcomes with python ✅ 2024-09-03
- [x] Incorporate hyperparameter tuning ✅ 2024-09-17


## 16/08, Fri - Meeting Jeff Hall with Brian

### Important notes
- depending on the age class N fixers fix at different rates. Makes sense - connects to other papers I've read.
- The dry forest has new data that has never been analysed in the way that we can do it.
- Most forests are regrowing on pastureland - rice isnt grown everywhere, and neither is sugar cane, some areas have more presence of one land use type than others.
- would be cool to start with just fire and move on.

### People mentioned
- botanist in his lab - understands lianas and biodiversity in secondary forests. Could be useful in conceptualizing chapter 2.
- Professor in Singapore could be met over zoom - not sure of their specialty?
- Greg Asner - 2012 data. he may have information on land use classification?
	- may have other lidar flights over agua salud done this past year and other regions for other regions - would have biomass for other years.
- Helena muller-landau would have that with drones.
- Etienne university of toronto used remote sensing 
- Casey cushman - jpl, tenessee oak ridge, helped lead the radar study from JPL
- Joanne palantier was catherine potvin's postdoc. she did land use classification for land slides. [[Regrowth on Landslides]]
- Raul Martinez - remote sensing people in panama canal authority. gerente of environmental division. they may have at least within the watershed.
- Milton Solano also - write him an email and ask. manage databases.

### Final product 
- regeneration potential for Panama - marrying with the probability of deforestation map
	- how forests regenerate from landslides?
	- hills and bedrock - this could be an interesting predictor too.
- conceptualizing chapter 3 - lianas, nitrogen fixers. Catherine also has botanists, and others in forest geo.

https://ensminger.csb.utoronto.ca/2022/08/31/our-drone-data-reaches-new-heights/


## 12/08, Mon - Coding and meeting Jeff Cardille

- Check with Gabriela if she is or knows someone who would be interested in leading the mining group at the workshop
Climatic variables should only matter when age is implicit. Careful - included variables that should not have been included together. It would have been helpful to think of the model conceptually first before writing the code.

## 09/08, Fri - Planning the week/organizing things
### Work task planning
- write chapter 1 - take a full day to advance on the whole thing as well as possible.
- write project for chapter 2 and plan workshop
	- fire for Panama, run it with as many categories as we can. Check the differences between running the model with more or less categories.
- read documentation on MAPBIOMAS

# Jul 2024
## 28/07, Mon - Submit abstract
Realized why nearest mature forest biomass calculations are not running for the whole country.

![[Ana Did Science Today.png]]

The extents are not the same. Fixing that on GEE.


Fitting the Gaussian kernel on R is not working:

```r
# 500 m res
mature_biomass <- rast("./data/mature_biomass_1k.tif")

w <- focalMat(mature_biomass, 200, type = "Gauss")

Error: cannot allocate vector of size 265.9 Gb
```

Next steps:
- implement biome/ecoreg switch
- implement error catch for GAM

Check for spatial autocorrelation

## 23/07, Tue - Run nearest neighbor in R

For paralellization - rule of thumb, it's good to check how much memory does it take on one core before choosing how many cores to assign the task to.

Apply for conference funding:
AGU
GIC
QLS
GREAT
QCBS

One issue with running the nearest neighbor with terra as rasters is that the distances were calculated in meters, and that requires different UTM zones to find nearest neighbors.

For now I continue calculating with matrices and later will check how to do all this in gee.

## 19/07, Fri - Writing

I have fixed the issues with code and finished the first iteration of the abstract. I spent some time preparing the thesis file on overleaf. Would be a nice thing to do over the weekend.

## 17/07, Wed - Finishing abstract
[B008 - Advances in Understanding and Constraining Uncertainties in the Terrestrial Carbon Cycle](https://agu.confex.com/agu/agu24/prelim.cgi/Session/224548) 

[B009 - Advances in Understanding and Predicting Forest Demography and Carbon in a Changing World](https://agu.confex.com/agu/agu24/prelim.cgi/Session/229276) 

[B010 - Advances in Understanding Land System Change](https://agu.confex.com/agu/agu24/prelim.cgi/Session/226148) 

[B073 - Novel Paradigms, Processes, and Emergent Behavior in Terrestrial Ecosystem Modeling](https://agu.confex.com/agu/agu24/prelim.cgi/Session/228979)

[B106 - The Global Carbon Cycle and Its Feedbacks with Anthropogenic Change](https://agu.confex.com/agu/agu24/prelim.cgi/Session/225532)

[B109 - The Use of Remote Sensing to Evaluate Ecosystem Restoration Approaches](https://agu.confex.com/agu/agu24/prelim.cgi/Session/228714)

[B112 - Tropical Forests Under a Changing Environment](https://agu.confex.com/agu/agu24/prelim.cgi/Session/224009)



## 11/07, Thu - Abstract and mature forest

18 of november to december 7th - Brian in Panama

I believe it is taking a while because the mature forest values are just too far away.

I will:
- export and use QGIS nearest neighbor to compare methods
- aggregate and run nearest neighbor on that

Must be patient - just let it run and work on the abstract.

- Was not necessary - I believe it was just a matter of scaling. The algorithm was running on the mature forest biomass resampled to 30m, which is completely unnecessary. I am running it again now with the original 100m resolution.

## 8/07, Mon - PRISM and mature forest

Getting mature forest biomass with relation to edge pixels.

Anna Spalding - or someone else in agriculture?
Martin Solano
Jeff Hall

Other data layers:
Jorge also has access to data from the department of agriculture of Panama with 1000 sampled points across Panama of soil nutrients - probably collected around agricultural systems.

GMA application for Panama

PRISM workshop section

Committee Meeting - Late October/early November


## 5/07, Fri - Edge effects and mature forests

Ask Jeff Cardille about spatial autocorrelation and his regrowth algorithm.
Check NLL
Check NA mature forest values
Pattern of mature biomass distance from border

### GAMs
Land use alone explains 12% of the variation. Splitting the data between training and testing reduced from 12.3 to 12%, so not very much.
![](https://i.imgur.com/hQdBKUl.png)


With linear model it's 10%
![](https://i.imgur.com/FcsjDhF.png)
The weird thing is the relationship between the land use metrics and the biomass of the surrounding mature forests:

![](https://i.imgur.com/yBL2ZRR.png)


### Optim
"data_5" - 5 years of land use, up to 30 years of age
"data_10" - 10 years of land use, up to 25 years of age
"data_15" - 15 years of land use, up to 20 years of age
"data_all" - no truncating history at all
all_cat <- "age", "num_fires_before_regrowth", "sur_cover", "fallow", "indig", "protec", "cwd" (cwd as cumulative water deficit)

### Mean biomass per ecoregion (nearest neighbor)
[1] "----------------------------------------------------"
[1] "data_5"
[1] "age"
[1] "R-squared: 0.264071556596866"
[1] "----------------------------------------------------"
[1] "data_5"
[1] "fires"
[1] "R-squared: 0.248694144368822"
[1] "----------------------------------------------------"
[1] "data_5"
[1] "age_fires"
[1] "R-squared: 0.265930958630639"
[1] "----------------------------------------------------"
[1] "data_5"
[1] "all_cat"
[1] "R-squared: 0.278682213112635"
[1] "----------------------------------------------------"
[1] "data_10"
[1] "age"
[1] "R-squared: 0.258415309528758"
[1] "----------------------------------------------------"
[1] "data_10"
[1] "fires"
[1] "R-squared: 0.242982017571527"
[1] "----------------------------------------------------"
[1] "data_10"
[1] "age_fires"
[1] "R-squared: 0.260463638075757"
[1] "----------------------------------------------------"
[1] "data_10"
[1] "all_cat"
[1] "R-squared: 0.271190433107168"
[1] "----------------------------------------------------"
[1] "data_15"
[1] "age"
[1] "R-squared: 0.250085077244723"
[1] "----------------------------------------------------"
[1] "data_15"
[1] "fires"
[1] "R-squared: 0.235855528106731"
[1] "----------------------------------------------------"
[1] "data_15"
[1] "age_fires"
[1] "R-squared: 0.252758992463627"
[1] "----------------------------------------------------"
[1] "data_15"
[1] "all_cat"
[1] "R-squared: 0.262614774813513"
[1] "----------------------------------------------------"
[1] "data_all"
[1] "age"
[1] "R-squared: 0.295260398927223"
[1] "----------------------------------------------------"
[1] "data_all"
[1] "fires"
[1] "R-squared: 0.265105767970166"
[1] "----------------------------------------------------"
[1] "data_all"
[1] "age_fires"
[1] "R-squared: 0.295990672664542"
[1] "----------------------------------------------------"
[1] "data_all"
[1] "all_cat"
[1] "R-squared: 0.304023715509109"

### Nearest neighbor biomass
[1] "----------------------------------------------------"
[1] "data_5"
[1] "age"
[1] "R-squared: 0.529855316899076"
[1] "----------------------------------------------------"
[1] "data_5"
[1] "fires"
[1] "R-squared: 0.525386920253416"
[1] "----------------------------------------------------"
[1] "data_5"
[1] "age_fires"
[1] "R-squared: 0.529977141644358"
[1] "----------------------------------------------------"
[1] "data_5"
[1] "all_cat"
[1] "R-squared: 0.53176720620989"
[1] "----------------------------------------------------"
[1] "data_10"
[1] "age"
[1] "R-squared: 0.502645183882817"
[1] "----------------------------------------------------"
[1] "data_10"
[1] "fires"
[1] "R-squared: 0.497680012673496"
[1] "----------------------------------------------------"
[1] "data_10"
[1] "age_fires"
[1] "R-squared: 0.502727440994759"
[1] "----------------------------------------------------"
[1] "data_10"
[1] "all_cat"
[1] "R-squared: 0.50305613964344"
[1] "----------------------------------------------------"
[1] "data_15"
[1] "age"
[1] "R-squared: 0.480715013826312"
[1] "----------------------------------------------------"
[1] "data_15"
[1] "fires"
[1] "R-squared: 0.474094172199312"
[1] "----------------------------------------------------"
[1] "data_15"
[1] "age_fires"
[1] "R-squared: 0.48088425770059"
[1] "----------------------------------------------------"
[1] "data_15"
[1] "all_cat"
[1] "R-squared: 0.481472423068221"
[1] "----------------------------------------------------"
[1] "data_all"
[1] "age"
[1] "R-squared: 0.514053925182426"
[1] "----------------------------------------------------"
[1] "data_all"
[1] "fires"
[1] "R-squared: 0.498690433074939"
[1] "----------------------------------------------------"
[1] "data_all"
[1] "age_fires"
[1] "R-squared: 0.515138794764705"
[1] "----------------------------------------------------"
[1] "data_all"
[1] "all_cat"
[1] "R-squared: 0.515824922512492"

### Fit asymptote - nearest neighbor mature biomass (raw)
[1] "----------------------------------------------------"
[1] "data_5" - 5 years of land use, up to 30 years of age
[1] "R-squared (fixed asymptote, fit growth rate): 0.47746951448223"
[1] "R-squared (fit asymptote, rate fit from age): 0.0134674823412842"
[1] "----------------------------------------------------"
[1] "data_10" - 10 years of land use, up to 25 years of age
[1] "R-squared (fixed asymptote, fit growth rate): 0.449495463965637"
[1] "R-squared (fit asymptote, rate fit from age): 0.00822052653618196"
[1] "----------------------------------------------------"
[1] "data_15" - 15 years of land use, up to 20 years of age
[1] "R-squared (fixed asymptote, fit growth rate): 0.422808759884437"
[1] "R-squared (fit asymptote, rate fit from age): 0.00711848868360519"
[1] "----------------------------------------------------"
[1] "data_all" - no truncating history at all
[1] "R-squared (fixed asymptote, fit growth rate): 0.444887876578953"
[1] "R-squared (fit asymptote, rate fit from age): 0.021890829768269"

### Fit asymptote - nearest neighbor mature biomass (mature_biomass > secondary forest agbd, within 1sd of mean ecoregion)
[1] "----------------------------------------------------"
[1] "data_5"
[1] "R-squared (fixed asymptote, fit growth rate): 0.445982932798548"
[1] "R-squared (fit asymptote, rate fit from age): 0.00178027477928929"
[1] "----------------------------------------------------"
[1] "data_10"
[1] "R-squared (fixed asymptote, fit growth rate): 0.409508387902555"
[1] "R-squared (fit asymptote, rate fit from age): 0.000341293852312481"
[1] "----------------------------------------------------"
[1] "data_15"
[1] "R-squared (fixed asymptote, fit growth rate): 0.374228168554021"
[1] "R-squared (fit asymptote, rate fit from age): 0.00242396898040558"
[1] "----------------------------------------------------"
[1] "data_all"
[1] "R-squared (fixed asymptote, fit growth rate): 0.434140919238666"
[1] "R-squared (fit asymptote, rate fit from age): 0.012970205717891"





Compared classification to [EC](https://developers.google.com/earth-engine/datasets/catalog/JRC_GFC2020_V1) and ESA Worldcover, and MAPBIOMAS 33 year classification is the most conservative (includes more consistent forests - understandable as it's using many years of history to classify, rather than doing it at yearly increments).


![](https://i.imgur.com/HebQ9nb.png)



I am realizing the biomass for edge mature forest pixels can be unreliably low because, well, it's an edge - it is the average of the biomass values in cleared areas and non-cleared ones.
![](https://i.imgur.com/IJOUX5O.png)
 
 ![](https://i.imgur.com/3X8Gfix.png)
 On darker colors, we see lower biomass values, and we can see how they are not as trustworthy.

I applied a similar filter as I did on the secondary forests on the mature forests that are being used as reference for the nearest-forest-asymptote calculation.

I was wondering if the trend would change whether I restricted ages and land use histories to include only older forests, or younger forests, that have been through long periods of pastureland. That did not change the R squared much. When I incorporated only younger forests, the

Remember that AGBD was the average in 1 hectare cells. I believe a lot of this is driven by cells that are classified as the same AGBD but are far away.

We need to consider only secondary forests that are not immediate neighbors, say less than 200m from a mature forest.

![](https://i.imgur.com/J7fLV84.png)


A limitation of the nearest neighbor algorithm, even after removing edges, is that there may be big patches of mature forest that are not considered if there is a smaller patch closer by:

![](https://i.imgur.com/v70kOd7.png)



![](https://i.imgur.com/Xvn8bZX.png)
![](https://i.imgur.com/QCqLasU.png)
![](https://i.imgur.com/LC1zay8.png)
![](https://i.imgur.com/RxJJoI6.png)


## 1/07 - Predict mature forest by environmental factors
![[Ana Did Science Today-2.pdf]]


# Jun 2024
## 11/06, Wed - Kriging and interpolation

Would be interesting to start writing the methods this weekend.

restricted maximum likelihood for GAMs instead of cross-validation

Erik Johnson - STRI soil labs
Log-log transformation changes the relationship from additive to multiplicative for GAMS.


## 10/06, Mon - Finishing writing

It has been difficult to push through writing something that I do not understand well and do not feel particularly excited about.
Maybe I just need to accept it will be less than ideal and just finish it and submit. I can always try again later if I want to get the fellowship for another part of my research.



## 4/06, Tue - Coding and writing

for fitting mature forest biomass - could use GAMs, or fit monotonic or unimodal curves, use something 


[academic_award_process_guidelines_2022.pdf (si.edu)](https://stri.si.edu/sites/default/files/academic_award_process_guidelines_2022.pdf)

1250 USD/month

- drone flights on agua salud
- land use classification comparison
- apply for 2 months

- Abstract is often the most important part.
- Make clear that this is a part of the broader picture and the goal of this chapter.
- Broader timeline and highlight the time you will spend in Panama.
- Highlight what has already been done for Brazil and build off on it for Panama.
- make explicit what will be done while I am at STRI.

Add a table for remote sensing products
like log-linear or a standard model?
GAM - reduce knots to 3


Philips et al 2

002 - increase in lianas in Amazonia

nearest few neighbors mature forest from secondary forests.

https://www.naturalearthdata.com/

# May 2024
## 31/05, Fri - GEE

Christian Seiler, at Queens - works with Earth System Models and Genetic Algorithms.

https://cseiler.gitlab.io/research.html

## 27/05

Got github copilot with the free trial - must remember to update it asap.

https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage

## 25/05 - 26/05, Sat - Sun - Stan considering distributions

There were many git issues. they were all solved with the config file:
```bash
[remote "origin"]
	url = https://[[personal access token]]@github.com/AnaZonia/moon_notes.git
	fetch = +refs/heads/*:refs/remotes/origin/*
```


Sigma should be thought of as percentage of true value that is expected to vary.

Dealing with censored data:
// either set parameters with a parameter with a lower bound of 
// or add a value with a distribution ranging from zero to the maximum year of colonization

> fit.gamma$aic
[1] 21223956
> fit.weibull$aic
[1] 21165728
> fit.normal$aic
[1] 21603847

## 22/05/2024, Wed - 
Every Tuesday, it's time to think over the week's tasks and prioritize.

Emails have been sent and there's been some good advance on the logistic side of things, but very little coding done as of yet.

## 21/05/2024, Weekly Goals
### Articles to read this week
- Forest restoration in practice across Latin America
- Flores 2024
- Global Forest Frag Ma 2023
- Zuquim 2023

### Emails to send
- Obsidian help group
- Andrew and Renata
- Jeff Hall
- Jeff Cardille

### Code to write
- Export rainfall
- Organize modelling in R
- Finish modelling in Python

Next week, I need to spend some time to think about PANGEA and the Alliance.
### Goals for next week
- Read over [[PANGEA - PAN tropical investigation of bioGeochemistry and Ecological Adaptation|PANGEA]] Ecosystem Structure, Function, and Diversity Working Group conclusions and make my points. Would be interesting to do this with Katie.
- Send [[000 Chapter 1 - Predicting Regrowth in Brazil]] summary to collaborators. Does not need to be anything too elaborate I don't think, just show where the code is right now.

## 21/05/2024, Tue - Supervisor meeting

- Run it with a flat prior
	- I already have, but that did not run with the parameters we have.
- Simulated annealing

Distinguishing between mature forests (all forest since 1985) and fallow would be useful.

Biomass data for 2010 - could that help, by adding more data - running it for secondary forests in 2010?

## 20/05/2024, Sunday
- sample and export data again to make sure it's the exact same.

![](https://i.imgur.com/H18r1f2.png)

Now I have time since fire before observation (2020), but I wonder if time before regrowth would be best (basically time before observation - age?)

Also, how long before regrowth was the fallow?

## 16/05/2024, Thursday

Email Jeff Cardille
- python script and dataframe
- proposal for research
- AVOCADO - improvement on it?
- Reaching out to MAPBIOMAS people for collaboration. Here is my summary on it.

foreach with lab supercomputer 
use so that each core could use a partition of the data
if it's gigs worth of data, ask for Brian's help on partitioning it
Each core is saving things - make sure that one core per computer is compiled first, then stop, then run everything else afterwards.

if running stan across multiple cores, I need to compile it first. it'll try and run and compile 
in R portion of stan code, dont run 30 instances, run only first. and run the dumbest version of it first so that it compiles.

## 13/05/2024, Chapter 1
- QGIS earth engine can be useful for publication-grade images

detecting changes - detect deforestation and regrowth
- seasonal changes
- classifying with seasonal patterns of each land use class
- uses bayesian stats to use previous classifications to inform future classifications

- what were you thinking of doing with Brian for this?

short wave infrared is a good detector of change in humid areas - so he chose NBR

SAR can't see some things we care about - so we inhibit the detection of things.

NISAR - L band allows for looking into cuts.
the BULC algorithm allows to identify changes - deforestation, degradation, and regrowth.

The restriction is cloudy pixels.

Check if different crop types have different phenologies. At least the most popular for Panama

It shows degradation - "intermittently weird" pixels. Can show selective logging! This could not be detected with a classifier.
- How does that differ from AVOCADO?

dynamic world has a lot of daily noise

- Creative ways of searching - hyperparameter tuner. Give a .py script with the model with an optimizer task and outputs.
- Send this to the collaborator.

## 10/05/2024, Chapter 1
- check when new protected areas were established.
## 09/05/2024, Chapter 1

[Mapa global de la altura de los árboles con resolución de 1 metro - MappingGIS](https://mappinggis.com/2024/05/mapa-global-de-la-altura-de-los-arboles-con-resolucion-de-1-metro/)

Worked a lot on the GEE script today - got to exporting the images in a much better way including restricted ranges of land use history.

Am having a hard time exporting to GEE since tasks don't seem to be running properly.

## 08/05/2024, Chapter 1
Mas hoje eu preciso focar em terminar de vez os códigos de processamento e análise de dados.

Restricting to forested areas in 1985 does not avoid the possibility that these forests are "fallow", meaning they were already disturbed before 1985.
The only alternative I can envision is maybe what was done by Jeff Hall's postdoc, in which she defined forest age stratification with landsat. I am unsure whether this would be doable for 1985.

### Goals for next week
- Read over [[PANGEA - PAN tropical investigation of bioGeochemistry and Ecological Adaptation|PANGEA]] Ecosystem Structure, Function, and Diversity Working Group conclusions and make my points. Would be interesting to do this with Katie.
- Send [[000 Chapter 1 - Predicting Regrowth in Brazil]] summary to collaborators. Does not need to be anything too elaborate I don't think, just show where the code is right now.

## 07/05/2024, Tue - Chapter 1

- Build a correlation matrix with R
- Check for multicollinearity. Correlation structures may not be found easily if they don't follow a linear trend.
- Check variance inflation factors.

**Sensitivity analysis** - checking how the fit will change with either 5, 10, or 15 years of history.

**Checking for different effects of age and number of fires** - remove or add each individual term one by one to see its effect.

**Preventing local minima** - use as starting point the fit of the last round - can only improve from the previous finding.

## 06/05/2024, Mon - Chapter 1

I'm realizing that there is no need to export all data all over again if I am restricting the "ages" vector - I can just export ages again, and rename it accordingly, and mask the unified image once it's time to export. Also, I can just export the unified image once and it'll be good - the other predictors can be added gradually.

Also could be interesting to verify what is the minimum age that is helpful to the model - should I add one year old forests? what about two, or three year olds?

There is good reason to believe there has been change in fire regime before and after 1985 - that's exactly democratization years.

[[Variáveis Censuradas e Truncadas]] - há maneiras de lidar com variáveis censuradas, que é o caso do histórico de uso de terra.

**Accessibility** - Missing data can be another parameter - another unknown value.

- Start from the smallest scale that makes sense with stan (constant parameters) just to get the syntax working
- Simulate data and run it with stan afterwards.

[brms: An R Package for Bayesian Multilevel Models using Stan (r-project.org)](https://cran.r-project.org/web/packages/brms/vignettes/brms_overview.pdf)

[Estimating Non-Linear Models with brms (r-project.org)](https://cran.r-project.org/web/packages/brms/vignettes/brms_nonlinear.html)
[Andrew MacDonald - Simple nonlinear growth (aammd.github.io)](https://aammd.github.io/posts/2022-11-21-growth-curve-known-age/)

[Andrew MacDonald - Discrete-time population growth in Stan (aammd.github.io)](https://aammd.github.io/posts/2023-11-15-ives03-ts/)


## 05/05/2024, Sun - Chapter 1

Since tomorrow I am meeting Andrew, today I need to take a quick refresher on bayesian to be able to keep a conversation going with him.

Exporting the image with the 30x30 resolution works before sampling for the points needed. Also, having it as image is best since masking and other operations can be done easily and quickly.

I'm realizing there is a lot I want to do regarding the project planning (reading the papers and all) but for now I should really just finish the code and the README.

## 01/05/2024, Tue - Chapter 1
After the weekly meeting:
- Andrew's idea to use Bayesian to infer what happened to old growth forests has happened to new growth would infer that the trends we observe for young forests are the same for old growth. We do not, however, know if burn rates were the same before 1985 as they were after.
- Therefore, the best way forward is to constrain history ranges. That could be 5 years up to 15 years of age, and see when the benefits start to diminish.

So, the goal for this week is to:
1. Finish writing the summary of options and send out the code, as well as the methods, to collaborators. Ask for advice, potentially to schedule meetings, to ask about the functional form and the optimizers.
2. Study bayesian so I can ask Andrew on monday about optimizers and how they work. Ask direct questions to him about the methods in general.
3. Finish implementing the hyperparameter tuner with Hossein
4. Mask only forests that were mature in 1985 and that were up to 15 years old. Test run for different configurations.

### Journal Club
- Ask Fiona about wall art
- [[Crouzeilles 2017 - Ecological restoration success is higher for natural regeneration than for active restoration in tropical forests]]

# Apr 2024
## 29/04/2024, Mon - Chapter 1
After meeting with Brian, the priorities seem to be to finish organizing the code and writing the summary of the project to send out.

sensoring - you haven't observed everything, but you can make inferrences from what you have not observed.

- Final goal is to compare the predictions with other results, plotting predicted versus observed.

## 24/04/2024, Wed - Chapter 1

Considering options to export feature collection to google earth engine.

Having issues because of the projection of the climate data. Trying to reproject.

When tried to stratifiedSample 1000 points per ecoregion first and then use reduceRegions:

LU_sum_sampled = LU_sum.reduceRegions(stratified, ee.Reducer.first(), scale = 30, crs = proj.crs())

That ran out of memory - too many pixels at too high a resolution. Ideally, stratifiedsample will be done directly on the image with all bands added.

Since that's generating "Error: Projection error: Unable to transform features into projection", that means the large resolution images must be reprojected first.

Adding biomass and mature forest biomass.

The code works well when it's sampled with categorical variables first, but export breaks when I try to sample with the higher resolution given (landsat). That's fine for now, but I'm going to double check what the consequences are.

### Journal club - Carbon offsets in Panama

Incentives for forest conservation and regrowth - a document we can do with Cristina, talk to Guido, and hopefully get it published in Panama.
- Should we do an infographic?

[[Shinbrot 2022 - Natural and financial impacts of payments for forest carbon offset - A 14 year-long case study in an indigenous community in Panama]]

[SoilGrids1km — Global Soil Information Based on Automated Mapping | PLOS ONE](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0105992)

## 23/04/2024 - Department Day
### Obsidian workshop
- What is Obsidian
- Advantages of Obsidian
	- Internal Links
	- Excalidraw
	- Canvas
	- Github
	- Digital Garden
	- Graph view
- What is Zotero
- How to link things?
	- Better Bibtex
	- Zotero for Obsidian
	- Pandoc
	- Templater
[[Obsidian]]

## 22/04/2024 - Chapter 1

- Hamiltonian Monte Carlo could be helpful to fit my model without getting stuck on local minima and having to do small adjustments with a weird functional form - I guess?
	- Asking Andrew about this would be awesome!
- Fiona is interested in what we have going for the Panama forest incentives document. It could be a good idea to work on it to make it publishable and useful and add it to the portfolio.

Sampling points - direct sampling isn't working to increase the projection of the higher resolution data (which I could just resample like I did for biomass, but maybe that's still unnecessary)

## 20/04/2024, Sat - Chapter 1

Stratified points won't export for the whole country at once. - I wonder if feature collections take more time, or is it the sampling process that takes too much computational power?

sampleRegions will sample over NAs so you end up with less points than what was wanted. so stratifiedSample really is the best way to do this. I think stratifiedSample wasn't working because it was being run with ecoregions as a feature collection, which was then projected to image - importing ecoregions as image made everything much faster.

Exports are going well. Now trying to export CSV for the whole country.

Now the question is that there are few points with non-pasture history. I will try to sample specifically those to run the analysis with them.

Also, I am adding last observed land use type and mature biomass which hadn't been exported properly before as images to the cloud.

fallow has a different resolution - recalculate it.
## 19/04/2024, Fri - Chapter 1

Some time this morning was spent cleaning, and then a bit more once arriving in lab so I chose how to track my time.

I like the simplicity of having google calendar open and editing it throughout the day, and having a look at my tasks as the day goes.

Looking at the code, a lot is already done. I managed to focus quite well for the first hour, and am still going. I'm thinking of how to keep track of things that I'd like to work on in the future while still prioritizing the task at hand.

I think google tasks may not be the best way to plan work tasks, although it does help keep me on track with what I have to do.

Chapter 1
- Get model running. For this, I need to have the CSV files exported and merged properly. The first one is now exporting and I just need to wait for that to finish and see how that goes.
In the meantime, it would be nice to look into:
- How the secondary forests look in comparison with a background - that can be done by clipping to an area of interest
- Mature forest biomass and fragmentation
- Organizing the code

Realized the masking needs to happen before the sampling and exporting.

Today, I got some work done, but it was still hard to get started. I think I'm still settling into the new way of things being.

The best way to get this to work well is to have interesting/useful podcasts going so I'm less easily distracted or tempted by running off-track.
## 18/04/2024 - Planning upcoming coding
Github hasn't been updated in a while. I remember I had some issues exporting the data from google earth engine, because I thought I needed to export tables right away.
I finally ended up exporting images to google earth engine, and found that to be way easier, faster, and more replicable. For a second I exported tiles of layers, but I now find that exporting individual layers is best (they all need to be in Landsat projection anyways).
I already know how to get the table from the data:
- create feature collection of 10000 randomly selected pixels for each region
- extract data for each one of them separately as a CSV
- merge all feature selections and run model there.
README needs to be fixed.
So the goal is to do all this tomorrow and write summary next week to send to collaborators.

Another thing I was working on was removing isolated pixels that could be misclassified - keeping only pixels with at least some amount of neighbors.

### Meeting
**Evapotranspiration/Climatic variables**
- Adding historical ET - Asking Catherine could be a good idea. Also, schedule a meeting with Fiona the following week to talk about the climatic variables and the soil map.

**Chapter 2**
- Jorge also has access to data from the department of agriculture of Panama with 1000 sampled points across Panama of soil nutrients - probably collected around agricultural systems. That could also be interesting for us to use for the nutrient map of Panama.

**Tree plantations**
If we're expanding to Cerrado and Atlantica, there are more tree plantations to consider.
- How does MAPBIOMAS classify tree plantations?
- Do we need other maps of tree plantations?

**Weekly Goals**
- Finish the CSV files
- Run the model with the integration of climatic variables
- Compare medians with total values. Consider last land use type, as well as all other variables.

**Next goals**
- Finish README and make code nice and reproducible for the collaborators to read next week
- Look in detail into MAPBIOMAS classification quality and which land use types does it do worse in. Also a nice preparation for when we reach out to other people working in land use classification. (Elizabeth, Jorge, Jeff Hall and Kendra)

## 16/04/2024

### Meeting with Jorge
Jorge is making a map of nitrogen addition in Panama by interviewing farmers. This should make a map of nitrogen usage by district, watershed, and land usage. Would be an interesting way to check if there are significant differences in ways that farmers fertilize the same crops depending on the part of the country they're in.

Jorge also needs history of mangrove change for a few parts of the country, especially this one:

![](https://i.imgur.com/zfWYkm8.jpeg)

So there's good room for collaboration as we work on things that are useful to each other. Keep Jorge posted on the progress of chapter 2!

## 12/04/2024
- [Oliver Coomes](https://www.mcgill.ca/geography/people-0/coomes) does interesting research in the geography department.
 
## 09/04/2024

### Meeting with Brian
- Interesting parts of Chapter 2
	- The effects of nutrient addition with Jorge

[[PANGEA - PAN tropical investigation of bioGeochemistry and Ecological Adaptation]]


# Jan : Mar 2024 - Panama and INPA
## 25/03/2024 : 07/04/2024 - Organizing and writing

Talked to Olivia Milloway about [[Science Journalism]].

**AAAS mass media fellowship** - place people in US institutions for summer media internships. Must be an American citizen, but a lot of the alumni would be cool inspiration.

### Encuentro con Jimena Pitty
After I spoke to her at the [[000 Ana Did Science Today#Science communication|NEO course]], it becomes more clear that I can work with science communication if I want. Along with Jeff Hall, she is preparing an Agua Salud exhibit at Culebra for children. Also, she is working with a Brazilian PhD student that has a background in biotechnology and is transitioning to education.
Thinking of the essays I'd like to be writing, she mentioned how it would be interesting to look into:
- how to communicate with farmers
- writing simple, eye-catching text like the STRI magazine does

### Soil data
#### Meeting [[Agudo, Dayana]] and [[Nottingham, Andrew]]

- pH is an indicator of a healthy soil microbial community
- microbial biomass related with total soil carbon
- stoichiometric ratios in microbial biomass could be interesting to look into, and that data seems to be available for ForestGEO.
- Total soil carbon content relates to high nutrients

Recommended contacting [[Dent, Daisy]] and [[Dalling, Jim]] for soil maps.

#### Meeting with [[Hall, Jefferson S.]]
- In general, geology-based soil maps are preferred.
- Attention to soil map classification systems. USDA system is different from FAO, and there are 
- Agua Salud is quite phosphorus poor - lower middle of the Amazon basin.
- rainfall often overlaps with fertility in soils
- We can compare 2012 to 2020 carbon to estimate deforestation and regrowth 
- nitrogen fixer identity matters. lai ha rao ecology letters paper
- Agua Salud has good allometric equations for dry forests.
#### Useful contacts
- [Kendra Walker at UCSB](https://emlab.ucsb.edu/index.php/about/our-team/kendra-walker) has done a 30x30 land use change map for Panama.
- [[Teixeira-Anderson, Kristina]] works with GeoTrees
- [[Davies, Stuart]] can give ForestGEO data, which would be very useful (everyone said that!)
- Kasey cushman - airborne and satellite data with agua salud data
- [‪Katherine Sinacore‬](https://scholar.google.com/citations?user=6fq4FOEAAAAJ&hl=en) is a previous postdoc

#### Reading
- Ben Turner/Condit paper - [Pervasive phosphorus limitation of tree species but not communities in tropical forests | Nature](https://www.nature.com/articles/nature25789)
- 2023 article on patches that are more likely to persist as secondary forest [Landscape context importance for predicting forest transition success in central Panama | Landscape Ecology (springer.com)](https://link.springer.com/article/10.1007/s10980-023-01694-y)
- [[Tropical carbon sink accelerated by symbiotic dinitrogen fixation]] - Levy-Varon
- [Feedback loops drive ecological succession: towards a unified conceptual framework](https://onlinelibrary.wiley.com/doi/full/10.1111/brv.13051)

I did a lot of mapping for the TAship as well - that took a few days.

### Marine lab - Sean Connely
He mentioned what I am interested in is Systematic Conservation Planning - using quantitative methods to inform policy. More applicable research than pure science.
- Hugh Possingham
- Mic McCarthy
- Paul Armsworth
- NimBios Institute - University of Tennessee

## 08/03/2024 - INPA

### Noemia Kazue Ishikawa
- trabalha com cogumelos e povos indígenas amazônicos.
Dr. Fidalgo e Dr. Prance são pioneiros na micologia, e Dr Prance na etnobotânica na Amazonia.
Izonete - Litter Decomposition and Ectomycorrhizae in Amazonia

A identificação desse fungo ajudou a promover a comercialização de cestaria indígena. O Marasmius sp. também é usado por aves para fazer ninhos (o fungo chama black horsehair em inglês).

Novo projeto
Diálogos científicos multiculturais sobre a sociobiodiversidade na Amazônia com potencial bioeconômico. 

**Buscar depois:**
- O livro dos cogumelos yanomami ganhou um premio Jabuti!
- TEDx Amazonia
- Ruby Vargas - Livro Cogumelos da Amazônia
- Marasmius yanomami - espécie nova de cogumelos

### Resultado das conversas com [[Costa, Flávia R. C.]] e [[Guimarães, Aretha]]

> Floresta amazônica tem fonte de fósforo de outras fontes - "não se pode dizer que há limitação de fósforo na Amazônia."

- Existem modelos de biodiversidade botânica pra Amazônia - Numeros de espécies e composição de espécies, baseado em dados de campo.
- duração e frequencia das estações secas é importante.

#### Relevant reading
- [[Figueiredo 2018 - Beyond climate control on species range - The importance of soil data to predict distribution of Amazonian plant species]] - Soil grids e mapa da [[Zuquim, Gabriela]] com base em samambaias para panamazonia.
- [[Zuquim 2023 - Introducing a map of soil base cation concentration, an ecologically relevant GIS-layer for Amazonian forests]]
- [[Flores 2014 - Fire disturbance in Amazonian blackwater floodplain forests]]

#### Relevant people
- [[McMahon, Sean]] - do STRI, trabalha com a Flavia.
- [[Quesada, Carlos]] - coordinates AmazonFACE.
- Adriana Esquivel Muelbert
- Andy Walker Oak Ridge
- Mamirauá - boas bolsas pra quem quer morar em Tefé
- PPBio
- [[Tuomisto, Hanna]] (fez um modelo de distribuição de espécies pra Amazonia)
- [[Magnusson, William E.]]
- [[Barlow, Jos]] (vem e fica em Belém e na Inglaterra)
- ForestPlots
- Oliver Philips - trabalha com a Erika
- Felipe França
- Hans ter Steege (author of Hyperdominance in amazonian tree flora)

## 26/02/2024 - 03/03/2024 - Trabalho de casa

**Modelagem de desmatamento** é uma área interessante também. Vi a palestra do [Carlos Souza Jr. ](https://geog.umd.edu/event/invited-guest-talk-31-carlos-souza-jr-preventing-deforestation-brazilian-amazon-geospatial) e tem artigos interessantes que eu já adicionei ao Zotero pra ler. [Imazon Case Study](https://centers.fuqua.duke.edu/yyyyyyyy/wp-content/uploads/sites/7/2020/11/FINAL-Scaling-Pathways-Imazon-Case-Study-5.11.17.pdf) em Paragominas também fala de estratégias com municipalidades pra evitar o desmatamento.

[[Debate da SBPC - O Futuro da Amazônia]]

- Planet - emailed Ruilan to ask for access.
- Copa airlines flight change is possible and free.
- Many emails have been sent and answered! Planned almost all relevant meetings for Manaus and Panama.

### Questões para Hugo
- Enquanto me preparo para voltar ao Brasil, o que eu preciso ter em mente pra ser uma boa cientista aqui.
- As colaborações no exterior - no momento eu considero um pos doutorado no Instituto Smithsonian, o que seria uma oportunidade interessante de talvez estabelecer parcerias com o Brasil.

Acho que não vale a pena eu investir no momento em aprender persa. Já sei todas as línguas que eu queria saber, a única que eu ainda preciso mesmo aprender é libras. Até nheengatu não vale a pena aprender agora, já que não sei se realmente vou poder usar lá pra frente, e quais as línguas das pessoas que eu vou encontrar. Francês também, já sei o suficiente; saber mais pra que?

Agora eu quero aprender história, arte, política, economia. E investir no meu corpo - exercícios físicos, dança, flexibilidade. Ler bons livros, comer bem, e dançar, e já tá bom demais. O resto, é a ecologia, o meu trabalho. Acho que é só isso que eu vou mesmo estudar daqui pra frente.

## 23/03/2024, Fri : 25/03/2024 - Return to work

==Finished my part on projects 3 and 4.== Decided to wait to contact the activist, Gabriela, before publishing - turns out neither person writing it is a journalist or has the time to dedicate to a full piece on Panamanian ports, so it is responsible to be careful with what info we put out to the public. It is best if after that, if we do want to publish it, to focus on the environmental impacts part, and leave the political-economical parts (including much of what was talked about with Andrés) to be developed later, after consulting economists and reaching out to other sources. Also, this is a long term issue. Ports have been expanded since Neopanamax and will continue to be until 2040 as far as we can see, so it's a long battle to be fought.


![](https://i.imgur.com/gLgPQSi.jpeg)
![](https://i.imgur.com/rNbpCjg.jpeg)

[[Prensa Neotropical - Puertos de Panamá.pdf]]

[[Ana Did Science Today.pdf|A história do pai da Cristina]], jornalista da Costa Rica cobrindo a invasão do Panamá.

## 2/2/2024, Fri : 3/2/2024, Sat - Pixvae

- Also curious about tides (much higher in the Pacific than in the Atlantic). Are they the same at each longitude at the same time?

### The Pacific

The reef is definitely healthier than the Caribbean one. Many sharks, turtles, dolphins, schooling fish and staghorn sea stars. The coral was layering on top of each other in a super interesting way, really looking like a forest canopy. <mark>I'm curious about shark movement and fishing pressures.</mark> Has there been a recovery in shark populations? I wonder how modelling can help point out helpful protected areas.

### The talks

**Diana** works on the effect of heating and salinity changes on the dominant coral species in the gulf of Panama and the bay of Chiriquí, where we are.
Gotta communicate with her about meeting Sean and sharing bayesian material.

*Upwelling and winds* - Because of the differences in Panamanian geography, the two bays have different temperatures and salinity levels due to rainfall. Corals are stressed with lower salinity (result of heavier rains) and higher temperatures, and their photosynthesis rates are lower.

I wonder if modelling the future of corals like this we can inform policy like Jon did with Hong Kong.

**Jonathan Cybulski** studies food webs.
O uso de isotopos em ecossistemas terrestres é mais complicado - I wonder why?
Fitoplancton fazem [[Photosynthesis]] C3 - would be cool to study nutrient fluxes in marine systems. How does it work without fungi? Jon mentioned marine systems have better documented nutrient data, and there's also a lot of large scale climatic and physical data, which would be awesome.

Bayesian statistics can also be useful for a situation of many predictors - here he is using only all fixed priors at 1, but then uses MCMC to predict proportion of contribution of each prey item to an animal's diet.

***Really cool application*** - prove that birds are eating biofilm to prove that an area is worth preserving.

Human-environment-climate interactions over thousands of years.

> Nitrogen is the baseline of all food webs.

Things become more enriched with nitrogen as they go up in trophic level (pee out light nitrogen and keep heavy isotopes)

The planetary boundaries paper shows that the global nitrogen cycle has been changed for decades because of human waste and agriculture.

Corals can assimilate almost any form of nutrients because of their symbiotic algae. This makes them resilient to live in nutrient poor waters (they can eat and get stuff from PS)

Hong Kong has a lot of cool corals, but also a very high concentration of people, so a lot of nutrient input.

It is possible to look at the history of coral reefs by taking a segment of the coral matrix, that can grow on top of each other for meters. This is a cool history of an ecosystem and climate!

He could identify nitrogen from different sources (the polluted river as well as the ocean). The results showed that there is less flow from the river because there has been a decrease in rainfall over 7000 years.

Massive coral cores grow like tree rings!

To tell the history of an ecosystem, it's necessary to know how corals grow. The differences between the nitrogen levels of different species can be corrected for through modelling given what each species eats.

He is doing very interesting applicable large scale ecology in coral reefs, looking at community composition and its change through time. He got to speak to the government about water quality, and the information is now used to restore reefs quite successfully! Since the stressor has been alleviated (it was only water quality)

Climate change is a global issue, but in local level there are other stressors that can also help like fishing and pollution. That can also help protect the corals for the climate change issues that are coming.

Well that's bad news for the shifting baseline case of climate change - the stressor won't really go away in that case.

**Diet** - Most of the fish from Panama comes from the Pacific. - *What was the historical human diet?*
Before this, gotta understand how did the climate baseline change over time.

Each point is about 50-150 years because that's how long a coral lives??

This is really cool - there are a lot of long term climatic changes over the last 7000 years which is interesting to keep in mind when looking at climate change!

Also looked at archaeological changes - comparisons between trophic levels can be made through different aminoacids which show the baseline of Nitrogen or show the trophic level.


## 30/01/2024, Wed - Mountain

Eu não me sinto muito confortável nas montanhas, mas fui assim mesmo. Foram conversas interessantes com Mulget, o etíope que correu desde a Patagônia até aqui. Ele me mencionou que o café arabica vem das regiões montanhosas da Etiópia e o café robusta vem das áreas mais planas do Kenya.

A vegetação do topo da montanha era interessantíssima, bem diferente do que se vê nas regiões mais baixas.

Não sei se tenho vontade de repetir a experiência. Foi interessante, mas não foi tão bom a ponto de querer fazer de novo o sacrifício de subir. Eu tinha a sensação de que eu não sabia o que eu tava fazendo, e eu acabei saindo cheia de mordida de bicho, que aparentemente não é um problema na Costa Rica, mas é um problema no Panamá. Não sei onde mais isso existe.

## 29/01/2024, Tue - Project Day

### Project possibilities
- bird friendly coffee/smart reforestation (carbon)/fruit agroforestry (local diet diversification)
	- things that farmers can optimize for, pros and cons of each
	- do better farming for nature and for people
	- future vs present outcomes
	- "why not" - if something is better and cheaper
	- highlight the issues - what can be more expensive
- this can be interesting for both government approaches and general communication

Been wondering whether to go talk to Alexis again. It would be interesting because of his connection to both places, but at this point time is so restricted I should try to reduce expectations for each specific project and really focus on learning what is important for me in the long run. It would be cool to sit and talk to him again, but there's a ton more things going on, and I gotta prioritize. También no sé qué fiable es por lo que dijo de Café Duran que no fue comprado por Colombia.

### Empresa Panameña de Alimentos - Sustentabilidad

Más grande corporación de alimentos en Panamá. Dueña de Café Durán. 80% of the market, and buy 50% of coffee of the country.

Hubo queda de producción nacional. Él dijo algo sobre la producción no ser suficiente a la demanda nacional?

Trabajan con el Banco Interamericano de Desarollo & FAO. Dijo de nuevo que hay un problema político, y las comunidades indígenas se pueden desarollar mejor si hay asistencia tecnica y material. Trabajan con la organización casa esperanza para prevenir el trabajo infantil, que niños de 14 años ya tienen que empezar a trabajar en comunidades indígenas.

**Proyecto Escuela de Cultivo de Café** - Mejorar acceso a mercados, prácticas sostenibles. Hay alianza del ministerio de desarrollo, la ONU y la EPA a hacer este trabajo de recuperación de producción pos-covid.
- Educación
- Equipamiento
- Acopo (storage)
Se genera conocimiento con los grupos de productores (aprender haciendo - aprentissaje participativa) y se difunde este conocimiento hasta otros productores de café. Se también usan videos a capacitar jóvenes.

El BDA (banco de desarrollo) ayuda con acceso a crédito.

Ya hay un documento de buenas prácticas agrícolas!

**Proyecto Granja Tulú Arriba Auto Sostenible** - Nutrición! Facilitan plantones y herramientas.
[Comarcas fortalecen prácticas de producción de café](https://www.panamaamerica.com.pa/sociedad/comarcas-fortalecen-practicas-de-produccion-de-cafe-1215921)
También hay necesidad de enseñanza financiera y de manejo de grandes fincas.

**Organización de productores cafeteros** - Hay menos cooperativas que en Colombia. La hay tiene más que ver con la exportación. También hay un problema muy serio con hierarquia y imposición sobre los productores cafeteros locales, y con intermediarios que sacan mucho lucro.

Plantar en tierra ya cansada y la necesidad de pousio (descanso inicial). Como passar por esse investimento inicial com comunidades mais pobres?

Arábica es un café suave, tiene balances diferentes. Robusta es un café más fuerte. En Panamá, la gente prefiere una mezcla tradicional. Colombianos y europeos prefieren arabica, Brasil es lo más grande productor de robusta del mundo.

La FAO does an inicial capital injection, and even after the first harvest, there is still not profit to make it back, so there needs to be a lot of inicial investment.

Se llevan a productores de café a una finca modelo también a aprender los benefícios a la biodiversidad.

> What Café Duran is doing with robusta could be useful reference for what can be done in Brazil with robusta agroforestry!

En Ipetí hay también malas prácticas - la gente quita la rama entera del árbol y después saca el café, en vez de sacar la frutita directo del árbol.

The question is whether or not this project is applicable at a large scale, and 

### Butterfly thermoregulation

Reflectance in butterfly wings is an adaptation for thermoregulation.

Tropical species were expected to be more vulnerable to temperature change than temperate species, but they were observed to be actually better at thermoregulation. The species are larger in size and this could explain this result, rather than some physiological factor. I wonder whether this would change if the model took size in consideration.

Butterfly wings are selected by predators and sexual selection, but also could be for temperature. For this, the temperature of dead vs live butterflies was measured (interesting method!) and also was expected that similar morphologies would explain thermoregulation better than similar phylogenetics. She sampled mimetic pairs across different clades of Heliconia. Turns out colors do affect temperature, but physiology and behavior do as well.

## 28/01/2024, Mon - Mont Totumas

**Shade cover** - percentage of branch cover. Since the apps to estimate cover are not always available for farmers on the phone, people are trained to work on eye estimates. It is super error-prone! It's unfortunate that there's these limitations, I bet there is a way to build an app that would calculate this more efficiently and would work on the farmers' phones.
75+60+55+20+10+20+40+40+45+55 = 42% shade
- People are unfamiliar with quantitative methods... also, there may not be a need to improve the precision of this method and there's bigger battles to be fought here, so maybe it's just a matter of prioritization that improving shade measurements is just not a concern.

**Tree diversity** - 25m transect, identify as many trees as you can and count individual species observed. Repeated up to 4 times to cover a full hectare to check for the fulfillment of the native species criteria.

**Tree height** - Using a pencil and a person of known height standing next to the tree, walk back until the pencil is about the same size as the person, and then see how many times the height of the person will cover the tree height.
9 Analidas = 14.4 m
7 Analidas = 11.2 m
12.8m average

We are also observing:
- ground cover
- epiphytes
- riparian buffers of at least 5m, hopefully 20m
- living fences
- insects

### Cloud Forest

**Bajareke** is how you call the mist in the mountain forest. Eu nunca tinha sentido isso nas florestas de Nova Friburgo, mas as florestas de lá também são consideradas florestas montanhosas (acima de mil metros mais ou menos). A altura daqui é 1900m, e o pico mais alto da Serra chega a 2300m, e Nova Friburgo a 1100 m. Apesar disso, outras sensações me lembram da Serra do Mar - a temperatura, a floresta densa.
- The forest here has a lot of berries - many amoras and tasty mountain guava!

**Biomass turnover** - Mature forest biomass here cycles every 250 years or so, meaning there is a mosaic of different succession stages. This is awesome for passive reforestation as you find seeds of all sorts of trees at all times. <mark> I wonder how this turnover happens differently in different ecosystems - why do temperate forests have longer-lived trees? How does that work in Amazon lowlands, and Southeast Asia? </mark>

### The Reserve and Regrowth
- The farm is set in the largest protected upland area in Central America. There is [[Páramo]] in the region, a very unique ecosystem. The farm was bought and passive regrowth began in 2008. Fallow lasted around 6 years, so the soil could recover from cattle farming. The initial intention was to just have a bird sanctuary and eco lodge, and later the idea came to have a coffee system.
- Plots are small and grown in between full forest. There are 160 hectares in total. In 2008, 50 hectares were pasture. Now 20 are pasture (for horses and a scenic trail), 10 are coffee, and 20 are actively reforesting.
- **Succession** - Naturally established trees were selected for ideal spacing and best shade species (deciduous are not preferred). Inga is an early successional tree that is good for shade, so it was selected and left behind. However, as a fast-grower with less resilience, it is more prone to pests which can decimate a monoculture. <mark>Do these species provide the needed habitat for native wildlife?</mark>
- Some plots received more diversity than others as it naturally regrew. Size and near mature forest cover seemed similar, so it is unclear why that happened.
- One grove was more managed than others - banana and Inga trees were planted for quick shade. Also since Inga trees are short-lived, young Inga are planted near old Inga so as they die, they can be replaced.
- <mark>Naturally established individuals are more resilient than actively planted ones</mark> - forest strains could be healthier somehow?
- This coffee farm is regrown on previous pasture, ranging from 10-4 years old. The 10 year old plot has surprisingly large trees - much larger than Ipetí. <mark> I wonder if with Planet data, I can build something interesting to study agroforestry success in mountain areas using high resolution data since 2016. Does Planet also have more bands than Landsat, to facilitate classification?</mark>
- There was a gradual phasing out of cattle that took 12 years from the moment of regrowth, since in the beginning there needed to maintain income from beef farming.
- Natural regrowth here was also possible because of many frugivores from bats and birds in the neighbor mature forests.
- Over time, Jeff expects that naturally there will be more late-successional species in the plot.
- **Riparian buffer** - There is no regulation in Panama for riparian zones. The distance of coffee to the river is established by slope (gets really steep near the river at times), changes in river course (flooding zones), and humidity levels that may be too high and cause mold.
	- Avoiding planting in naturally moldy areas, rather than apply fungicide, is an aspect of organic farming.

### Agroforestry practices
- Dead vegetation is left in the soil for organic matter to fertilize the coffee
- Many insects everywhere, good food for birds!
- No understory shorter than the coffee to prevent mold
- There needs to be a perfect balance between sun and shade - around 40% shade is ideal.
- Coffee is profitable, but it takes a while to transition as the soil needs to recover and then the trees must grow and fruit. Because of the cold, in the mountains coffee takes longer to fruit (6 years in comparison with 3 in Ipetí) and each year the fruit takes longer to ripen (9 months vs 6 months in lowlands). However, the slower growth makes the bean denser, which is higher quality.
- Shaded coffee plants are visibly healthier, with darker leaves.
- Different management styles can occur in the same farm, due to the needs of different coffee types, experiments on coffee productivity, stage of recovery of the land, or land use legacy (depending on the previous use of the land before being used as coffee).
- The agroforests here look much larger and healthier than the ones in Ipetí at the same age.
- Coffee farmers can get about 50 cents more per pound for certified bird-friendly coffee and an advantage for having the same buyers every year.
- **Consumers** in North America, however, tend to favor organic coffee to sustainable (Annual Report)
- **Brazil** - Coffee in Brazil is mostly machine farmed, while here in the mountains it's harder to get machinery. Also, in Ipetí and Periatí, much of the soil was damaged by machine-farmed rice.
	- Jeff has travelled to Brazil and visited two coffee farms - Un Café in São Paulo (by a Japanese family) and Grau in Cuiabá.
	- Coffee here is arabica, but in the Amazon it's robusta (lower quality). Jeff mentioned it would be hard for high quality coffee farming to be doable in the Amazon due to the hot lowland sort of forest, and it seems like local species would grow better. <mark> I wonder if cacao is a better fit for the Amazon.</mark>
	- Melissa is more pessimistic about working in Brazil. She said it is hard to get people interested in growing sustainable coffee as the farms are mechanized. Maybe there needs to be culture change?
- **Peru** - Melissa mentioned there is a law that says whatever land is forested in a person's property, will be given to the government. It's an active incentive for people to deforest so they can keep their land! <mark>I wonder how private forests are managed in different parts of Latin America.</mark>
- **Batipa Reserve** in David is a lowland teak plantation. Landowners prefer to keep the understory cleared so their workers have easy snake-free access, but studies have been done to show that having native trees in the understory is actually helpful. Interesting to think of planting <mark> non-native timber trees as well as native trees for selective logging.</mark>

### Environmental factors
**Microclimate** is a way bigger deal than I originally thought. In the mountains, they are reliant on the positions of the mountains and how that affects the mist that comes in the dry season, and also the breeze that is essential to prevent mold.
- Because of this, it's hard to tease out the effects of climate change. Lower areas can have more issues with humidity (which matches what [[000 Ana Did Science Today#Alexis|Alexis]] said!) since here the clouds hold back a lot of the heavy rain. He has noticed more extreme weather events. I am concerned that it may be hard to explain differences in microclimate in the mountains, and that could make it hard to model regrowth in such a climatically patchy region. Another reason why <mark> my model probably won't work in the mountains...</mark>

**Loess** soil -  <mark>I would like to get to know more about soil types in here and in Ipetí </mark>

### Social context
This place was built by workers from the neighbouring regions. The people settled in the past for subsistence farming and were given uso capião/direito de posse/homestead by the government that allows them to use the land, but not sell or mortgage it. There is also a Ngobe reserve nearby, and indigenous peoples used to also work on these farms for the campesinos.
The natural reserve established nearby took off the right of people to homestead, so only the largest two out of all of them are left today and still do beef and subsistence farming.

People here don't eat a lot of fruits - I heard a lot of that is because of *American diet influence*, as people learned to eat more fried foods and meat. <mark>I wonder if a comparison with Colombian and Costa Rican diet would show a lesser consumption of fresh fruits by Panamanians, and how much that changes across class.</mark>

Over time, children of these families wanted more to work in other things. Jeff also says that it is important *to allow people to not rely on the forest to make a living,* and that for that there needs to be roads and schools built around isolated homestead communities. I see an appeal to that, but I also see a difference between for example wanting to build roads near isolated indigenous communities that are still subsisting sustainably and healthily.

### Wildlife
 **Pumas, jaguars and tapirs** are present.
 - There are more jaguar observations now - could be because of better placement of cameras, but also could be because there are less hunters now and there are more prey mammals now.
 - female jaguars need to keep their cubs in the same place for up to 8 months, and bring them food. In the mother's territory there are overlapping males, so a male cub will leave the mother at one year old to avoid conflict. A female cub will stay with the mother for two years to get more hunting training.
 
**People's reputation improves if they work more sustainably** - It was also noticeable how the reforestation workers in Ipetí spoke about their work with pride, and in general poachers also gain status if they shift activities to ecotourism. <mark>Would be interesting to explore pros and cons of ecotourism as a solution.</mark>

### Consumers and power
Consumers are mostly in the US, Canada, and Japan. Much of it is sold in gift shops at zoos and aquariums.
Not as much is sold in Latin America. Then, it makes sense why the funding would be done for North American birds. It is unfair how the purchasing power of consumers is determinant of where conservation efforts are sent. However, looking at the annual report, it seems like there are also efforts being made in other parts of the world and there is more efforts into 

**Criteria for bird-friendly coffee**
![](https://i.imgur.com/dUm3mfu.jpg)

- Organic
- Zero deforestation (10 years)
- Biodiversity conservation
And either:
- Agroforestry
	- Average 40% shade cover
	- 10 species for hectare, over 60% native
	- No bird hunting allowed
OR
- Forest conservation (pilot - more common in cocoa)
	- Forest area is equal than or larger to the bird friendly crop area
	- No more than 2km away from production area
	- Reserve management (prevent logging and hunting)

**Best practices**
- Planning for canopy layers
- Not removing fallen branches or epiphytes
- *Traceability* - keeping certified products from mixing with non-certified on the production path from farm to consumer.




## 27/01/2024, Sun - Ciencia Social en Volcán

![](https://lh7-us.googleusercontent.com/NQ5hUOuPLA1VhqMlf1hfaaopCwmBXSo_fe4f5h_xSI64yRLfnAIof61cpc2wjF4tD4s9Ke_bPd_o-cmFxZjkjVsvFEIWMl_f8xTYRrd-VXY62Oiw0gWrwwHj609Ayby12Lkr7xKs7HIkMkR2gRlXuc-ofw=s2048)
### Roberto y su familia

- Roberto trabaja en turismo y rescatismo en el volcán Barú. Turistas vienen para los miradores del volcán y se quedan 8-15 días subiendo el volcán.
- **Buena vida en Volcan** - la gente no quiere salir de aquí por lo caro que son las cosas en la ciudad grande. Hay familias que viven por generaciones aquí y los niños se quedan - diferente de Ipetí...
- Hay almejas de río (conchas). Water here is extremely high quality, so much that it's won prizes for it and there's awesome local beer!
- Dice que hay poca reciclaje y hay humo tóxico de quema de basura a veces.
- Su familia tiene cultivos de lechuga, maíz, cebollas, y plátanos. Usan abono natural, insecticida o fungicida cuando necesario.
- Hay muchas hidrelétricas en la región, pero la luz se va todos los días. La energia se vende a Costa Rica, que solo produce energia renovable suficiente a 90% de sus necesidades.
- **Control de natalidad y salud** - dijo que está muy bien en la región. También los perros - en Ipetí eran débiles y enfermos, pero aquí están saludables y hay pocos callejeros. Pero todavía se queja de la salud pública. Como dijo Daniel, es cierto que medicaciones cuestan bien caro, pero yo me quedo confundida con eso. Cuando me fui al hospital fui muy bien recibida, y la gente en Tortí parecia satisfecha con el cuidado, pero puede ser solo un momento específico

### Alexis
Cafetero, trabaja con Durán. Tiene su cultivo pequeño en su casa.
- Hay muchas **variedades de café**:  Caturra, caracolillo, mormon, magarojipi. Caracolí es robusta, más acido, y los otros son variedades de arabica, más suave. Las montañas son mejores a cultivar arabica, bajo sombra.
	- Dijo que Café Duran fue comprado por Colombia (pero no parece verdad). Hay confederaciones de café (Café Balboa) que también trabajan con la gente. El café de diferentes partes de Panamá (Colón, Coclecito, Volcán/Boquete, Veraguas)
	- Durán tiene finca propia pero también compra directo con la gente.
- **Cultivo** - The water is a blessing and a curse. The main concern is the mold (Mycena citricolor) that grows on coffee when humidity is too high. With climate change, there is more rain, so there is also more need for fungicide.
	- La broca del café (besouro Hypothenemus hampei) está siendo derrotado con una cepa mutante en qué el gusano le come a otros gusanos.
	- Excremento de gallina es un buen fertilizante
	- Es dificil quitar de todo la ganadería, pero se la puede diminuir. Así como el uso del pesticida - si no le quita de todo, se le puede diminuir.
- **Diferencias entre Ipetí y Volcán** - Aquí la gente tiene mejor calidad de vida. El problema es que los incentivos no llegan a la gente allá - unos agarran mucho y no llega a los demás. Hay gente preparada, pero hay necesidad de *entrenamiento*.
	- Allá también los santeños/colonos dañaran al bosque del otro lado de la carretera, que también dificulta mucho la vida de la gente.
	- La calidad de suelo varía, pero aquí hay ceniza volcánica.

### Frank
- Trabaja en la cafetería. Los turistas son de la Ciudad de Panamá, de EEUU o Europa, a ver el volcán o hacer ecoturismo/agroturismo. Muchos se jubilan aquí.
- **El río Chiriquí Viejo** era chevere para bañarse y pescar. Las hidroeléctricas dañaron eso, hace 5-10 años. Ellas cortaron la dirección de movimiento de los pezes que no lograron más subir el río a reproducirse. Las concesionarias fueran vendidas a compañías de afuera. La gente protestó, pero no lograran impedir las construcciones.
- Hay monopólio de partidos políticos, entonces es difícil que todo cambie (qui pro quo).
- Las calles principales son limpias, pero hay problemas en otras partes de la ciudad. La basura va a un vertedero, dónde  la quema.
- Los invernaderos están más lejos, donde se cultivan las flores y tomates, a protegerlos del frío y de insectos. En su dirección, hay Cerro Punta, donde se cultivan fresas, cerezas y vegetales.
- **Self-subsistance** - the community produces everything it needs, and some more of it comes from the neighboring community of Cerro Punta.
- **Reforestación es excusa para la extracción minera** - hay compañías que se logran tierra con la intención declarada de reforestar, pero hacen minería. La montaña es muy rica, incluso en oro, entonces se quitan la tierra a la gente más humilde.
- Hubo una guerra con Costa Rica por el território de la región (hay un monumento a eso en el límite con Costa Rica). También huvo disputa de Costa Rica con Nicaragua que se resolvió con diplomacia.

### Sandy y Teresa
- **Parque de los Caídos** - los mártires pelearon contra los militares que empezaron un golpe de estado a empezar la dictadura de Noriega aquí. Noeriega mató a los padres que defendían a la gente, como el padre que empezó la cooperativa de la región del projecto [[Panamá - comunidades de Piedra y Piura|ENVR 451]].
- **Hay apoyo a EEUU a pesar de la matanza** - Tereza tenía una gratitud por el fin de la dictadura. Aquí puede ser que la gente tenga más gratitud a los EEUU por la violencia de la dictadura que empezó aquí - los militares quitaban tierra de la gente, y torturaban. pero Sandy dijo "the Americans will go wherever there is money"
- **Trompeta de Ángel (floripondio)** - Sandy trabajó con Ubaldina la curandera. Es una planta medicinal que se usa como expectorante, bronchidilator para asma, y relajante pero también tiene propiedades alucinógenas. Teresa, muy religiosa, le tiene miedo a la planta,  La polinizan murciélagos y abejas.

### El día pátrio
Nos fuimos a ver el defile del día pátrio. Fue interesantísimo ver el patriotismo de la gente aquí, y cómo eso no existe de la misma forma en Brasil. Creo que eso puede ayudar mucho a nosotros si nos quedamos más patrióticos como los Panameños, y la buena amistad con los vecinos ya que huvo una parte del defile que eran Costaricenses.

### Observaciones generales
No sé si la gente estaría así de abiertas en un grupo de hombres como en un grupo de mujeres. **Las personas tienen la tendencia de tener más confianza en mujeres** en general, y la manera que nos habló la señora - "encontré tres niñas estudiantes!" - me dejó la duda si hubiéramos sido invitadas a la casa de la maestra católica si fuéramos hombres.

**El radialista en la panadería** - el dueño de la Panadería California es un señor que trabaja con rádio, y parece conocer mucho de la historia del pueblo. Quisiera ir hablarle y preguntar de los deditos de miel, pero no logramos tiempo.

Presencia de iglesias evangélicas y católicas, pero **no encontramos iglesia central**. 

Hay **paja canalera** cerca de la carretera - a ver si es un problema a la agricultura local

**Desigualdad social** - las casas de turismo tienen arquitectura europea y son muy fancy, pero las de las personas en general son más humildes. La gente cerca de la carretera todavía parece vivir bien, pero puede ser que no sea bien así más lejos de la carretera.

La vestimenta tradicional Ngobe se llama Nágua.

The old indigenous art from here looks Mayan. Parece que por la explosión del volcán hace mil años, puede ser que eso ha desplazado las poblaciones originarias de aquí.
    
### Melissa Mazurkewicz - Bird-friendly coffee
American, but 12 years in Panama City.
Works in the resilience center with Ana Spalding and Diana.

"If you take care of the birds, you take care of most of the big environmental problems in the world"

3 billion birds have disappeared since the 70s in North America, 2.5 billion of which are migratory.

> **Lack of monitoring in developing countries.** It's really sad to see the data desert in South America. The fact that the map shows higher diversity of bird species in Canada than in Brazil says a lot.

**The main threat to birds is habitat loss** - as it is for most everyone else too I guess. Also, the insect decline is a big issue for birds.

The habitat in farms is very important to migratory birds, also as Panama is a path for them in between the continents.

With more sun, coffee grows faster, but it needs more nutrient input from the farmer. In agroforestry system, coffee will grow slower but rely on less fertilization since the trees provide that. <mark>Are they more likely to use nitrogen fixer trees for this?</mark>
75% of coffee in latam is in open areas, but agroforestry has 4x the bird diversity.

I am concerned about how focused on North America this is.

> A twelve-year study in Costa Rica’s human-dominated agricultural countryside found that 62% of bird populations declined over the study period, with most of these declines occurring in more specialised, sedentary and/or insectivorous species.

Organic, shade cover, tree diversity (10 species per hectare... what are these species?), zero deforestation.

Would be interesting to see what Jeff Hall has to say about this. Is the diversity of trees/forest composition chosen in a way that it supports endemic bird species?

- How does that address both endemic and migrating species?
	One PhD student is working on this, and the species are chosen based on what is available around, but it does not seem like supporting tropical species is a priority here.

50% of predation of coffee broca in Jamaica is migratory birds.

This seems like the sad old thing of supporting the tropics because it matters to North America. I doubt this would be happening if it wasn't for the NA bird decline, and it does not look like endemic tropical species are mentioned at all.

There is a fungus that is parasitic and eats the broca.

Bird-friendly cocoa is also happening.

The agroforestry system won't provide the same biodiversity as full forests, but it does provide better services than a traditional agricultural system.

- Is certification providing enough incentive for producers to join the program?
- What do we do for producers that can't fulfil all the requirements to still be able to be sustainable? Often it's hard for people to get certified because they can't be organic, but they can be trying very hard to conserve forests otherwise.

They are researching with farms in Peru and Colombia as well. Nespresso farms - Nestlé's presence is definitely a reason to be alert, as it is funding the research.
- these farms are being widely studied - insects, fruits, flowers, trees.

Birds are separated in functional groups (generalists, open area specialists, forest specialists)

Incorporating native species can also be hard as seeds are not always easily sourced.

In shade forests, some trees can be harvested. Selective logging less than 40% is not considered deforestation.

[SELVA – Investigación para la Conservación en el Neotropico](https://www.selva.org.co/) 
Susan Cook-Patton also works with carbon and coffee farms.

Outreach work is also done to communicate with farmers and the government.

- What kind of pesticides are used?
- Why are birds the umbrella species chosen here?

Ruth Bennett
Katherine Arauz-Ponce

### Pessoal
É frustrante como os benefícios à América Latina são meio que secundários aos benefícios à América do Norte. As universidades panamenhas têm dificuldades e os estudantes vão estudar fora e não existe parceria de universidades panamenhas com o Smithsonian, mas os estudantes de McGill têm uma parceria antiga com o Smithsonian e enviam estudantes aqui há muitos anos, e só agora temos estudantes latinoamericanos no curso, embora esses são as pessoas mais comprometidas com o desenvolvimento dos trópicos. Os benefícios aos pássaros endêmicos não são nem mencionados, e a queda de população de pássaros endêmicos não é nem mencionada. As vantagens às espécies nativas parecem ser um benefício colateral aos benefícios às espécies-foco, que existem nos EUA. Ainda assim, as coisas têm sido bem piores no passado, e agora é meio necessário aceitar que não vai haver justiça perfeita tão cedo, e tentar lidar com o que a gente tem pra hoje, e tentar melhorar.

## 26/01/2024, Fri - Scicomm and Coiba

### Science communication
**Talking to Science Deniers** - Speaking to Jimena, science communicator focused on children, fue muy interesante como aprendizaje de como estabelecer confianza en la ciencia. Ella dijo que es importante hacer preguntas en vez de confrontar a la gente con fatos. Parece tener mucho que ver con el método socrático, pero todavía me parece increíblemente difícil.
- Hay que practicar, y la práctica es difícil, pero necesaria. Also, each person is unique, so what works with one may not work with another.
- The older generation also never learned to discern fake news as they did not grow up with this information overload.

> Things you think and feel by yourself are more likely to stick.

**Kids** - Teaching the scientific method to adults is not the solution, but it can work with children. Also, kids often help change the minds of their family members, which can work better than us trying very hard.

**Q?urioso** - Hay un [laboratório educacional](https://stri.si.edu/es/educacion-y-divulgacion/qrioso) cerca de dónde hay las exibiciones de los animales. I found it sper interesting how they made an environment that looks and feels like a laboratory, but is interesting and exciting for kids of all ages to explore. Something like this, as well as conversations with actual scientists of similar backgrounds and potentially visits to real laboratories, could be an interesting way to help encourage interest in science.

I've felt concerned in the past about how to approach science outreach in Latin America, given the difficulties of life as a scientist. Still, we can share what we know and let kids make their own choice. We can only be responsible for our own experience.

### Travelling to the Pacific
John is a geochemist working on historical ecologist focusing on the past 10k years of Panamá. He studies human interaction with coral reefs and works with archaeologists.
- The Panama istmus closed off 3 MYA
- The Caribbean has the same temperature year round
- Corals can receive indirect impact from humans through fishing, pollution, sedimentation.
- As Carrie said, faster growing corals are less resilient, just like trees.

### Catalina - Coiba

The protected areas of Coiba are connected to multiple other large protected areas, including Galapagos. It is a system of islands. 

Hard corals photosynthesize, so they need to be in shallow water. Soft coral can be everywhere because they mostly filter the water for prey.

29-30 degrees is the threshold for coral bleaching.

She has worked with fishermen in Coiba, doing surveys on nets and fish size before and after regulation. Could be useful information for the project.

## 25/01/2024, Thu - Project day

I am seeing my career following a Brian-like path - a modelling lab that intersects a lot with social methods, minimal but present field work (mostly through collaborations with field scientists), and applications across a broad variation of ecosystems. 

## 24/01/2024, Wed - Fish and Fungi

Muitas conversas sobre a descoberta de espécies novas.
### Carlos Arias - Electric Fish
With an electrode, we detect fish in the river and catch them with a net. The idea is to compare these populations with the Bocas del Toro population, to help identify a new species.

There is variation across the tone of the electric signal across fish, and it's a way to discern populations.
- the populations in Gamboa, Darién, and Bocas are very different, and were isolated about 10 million years ago, with major geological changes with the rise of the istmus and the formation of the Andes and the Amazon basin.
- There are multiple criteria to determine what is a new species, and these thresholds of genetic difference vary among biologists. Some people are "splitters" and others are "lumpers" in how they do taxonomy. Crossing studies to tell whether populations can successfully interbreed is the most foolproof method (everything else is just trying to test for potential of successful reproduction)

### Luis - Fungi

Heterotrophs with a chitin cell walls, that excrete digestive enzymes and then absorb the digested material. The body is called *hyphae*, and many hyphae make a *mycelium*.
- **Ascomycota** - bag-shaped fruiting bodies
- **Basidiomycota** - larger structures

**Mycologists** study fungi, slime molds and stramenophiles. It's super interesting how some of these living beings are a very weird in between plant-animal-fungus-protist-????
- **Marine fungi** - what are they?? <mark> how does the nitrogen cycle in land compare with the cycle in the sea?</mark>
- **Hyperparasites** - fungi that eat other fungi!
- **Entomopatógenos** - parasite insects and spiders!

There is a huge potential to study fungal taxonomy. A very small percentage of them is known, and the species can be identified through sequencing eDNA to look for the fungal "fingerprint" locus and then matching it to existing databases.

It was exciting to hear about awesome research going on in Brazil, and to think of Brazil as a leader in Latin American science that can help establish that network.

Coffee and cacao can have 200 species of fungi in one leaf. <mark>I'm still super interested in endophyte fungi and would love to learn more about fungi-plant symbiotic relationships.</mark> Seems like some of this fungi deter insects.

**Biodiversity loss** - It's sad to realize how many fungus species we are also losing with deforestation, and how little of them we know. Eating them helps know them - people that historically consume mushrooms understand them best.
	[[Agroforestry|Non-Timber Forest Product (NTFP)]] - Os cogumelos yanomami também crescem no Panamá, e são cultivados e consumidos. Eles crescem depois que a capoeira é abandonada depois da queima e cultivo da mandioca.

## 23/01/2024, Tue - Arduino and Tupper talk

Arduino is coming together easier, and I appreciate having a concrete way to see the outcome of a script, rather than just doing data analysis.

### Geology
The Amazon and the Andes are about 10 million years old. Like Amazonian wildlife colonized the tropics, temperate north american wildlife colonized South America temperate zones. The Andes were a path!

I'm remembering the book I read as a kid that denied climate change, saying molten ice won't raise the sea level.

The sea level today is only one among many in history, which was usually higher or lower.

Deglaciations happen slowly since the high albedo of white snow reflects heat.

Oceanic plates are thin, so they go under when they collide with continental. The caribbean plate, however, is thick, and the collision with the Pacific makes the volcanoes of Central America.

### Tupper talk

May be interesting to study drought resistant individuals for reforestation.

Met Yu-yun Chen, studying flowering and forest growth with ForestGeo in Southeast Asia (Malaysia? Originally from Taiwan, like the speaker). Was working with Helena Muller-Landau.

- trees with more branches and basal area recover faster from disturbance  
- seed traps showed few seeds for abundant species. One big reason is seed predation on the canopy. The seed traps exclude predators well.  
- Taiwan is an interesting place to study isolated communities in mountains  
- 17 years of seedling census, 20 years of plot age  
- general linear mixed model  
Compared survival and growth  
- a high recruitment year had positive effect on survival  
- demographic process model - survival, growth, and growth transition from seedling to sapling  
- 47 years for 2m sapling? That's super slow  
- damage to living trees as cost for the carbon budget  
- 42% of biomass loss in the Forestgeo plots is due to damage to living trees (mainly in disturbed areas like Taiwan with the typhoons)  
- high rainfall increases growth even in wet forests in Taiwan because of typhoon. Maybe loss of leaf area could allow light in and allow growth.  
- frequency of disturbance is not as important as intensity of disturbance.  
  


## 22/01/2024, Mon - Projects

### Essay 3 - Positionality

La Latina puede salir de Latinoamérica, pelo Latinoamérica jamás sale de la Latina. Even after having left my country to go study abroad, tudo que eu tenho visto é moldado pela minha perspectiva brasileira. Nascida na Zona Norte do Rio de Janeiro, filha única de mãe solteira (e jornalista!), desde cedo fui impactada pela injustiça que afeta a natureza e os seres humanos. Minha paixão e curiosidade por tudo que é vivo me levaram a desejar uma vida dedicada à ciência. O valor que a minha família dá à educação, bem como o grande esforço de professores engajados, me abriram portas pra que meu desejo pudesse se materializar.

I left Brazil with the desire to acquire skills and experiences that would not only enrich my life, but make me a better scientist in service of Brazilian nature, bringing the knowledge from abroad and teaching the next generation. It has broken my heart to see the inequality that exists not only across the very steep, unclimbable without proper equipment, social cliff in my hometown, but also at a global scale. For a while, I have struggled with homesickness, and feelings of exclusion created an aversion to much of what originates in WEIRD (Western, Educated, Industrial, Rich and Democratic - or the Wealthy Ensuring Inequality by Raiding the Developing?) societies. Maybe I have given white nationalists a bit of a reason to be afraid of "reverse racism", as I am much faster to trust people from the global south than europeans and north americans, and have multiple times openly expected the worst from them.  Eu lembro da sensação de tristeza por não ter olhos azuis, de olhar os estrangeiros como pessoas mais interessantes do mundo, e da frustração por não ter tido as facilidades que meus colegas estrangeiros tiveram. Sendo uma mulher branca brasileira, de classe baixa, eu sempre tive expectativas muito altas pra mim, e essa sensação só piorou com o choque cultural e a xenofobia que eu encontrei na América do Norte. I've found my chronic feeling of inferiority is also due to internalized racism. I feel I need to be specially extraordinary to feel like I am as good as my white counterparts that went to good schools. This disparity is much lesser with other latin american people, so I tend to feel more comfortable with them.

Thankfully, having met such WEIRD people that have treated me and my culture with respect has helped me overcome that bias over the years, and it's much less of a toxic voice in my head as it used to be. Ahora, yo realmente creo que como latinos, necesitamos allies en países ricos para que nuestra lucha tenga frutos - solos, es más difícil vencer enemigos fuertes y poderosos.

Déjà au Québec, j'ai étudié la biologie et les, mathématiques, et j'ai reçu une éducation d'elite qui a bien sûr changé ma manière de voir la nature, et même ma ville et mes compatriotes. C'est difficile d'encore vivre dans une société aussi differente de la mienne, mais je comprends la necesité de rester au Canadá et d'étudier dans une institution comme McGill, surtout en un moment politique compliqué au Brésil avec la takeover de l'extrême-droite.

Viviendo fuera de Brasil, también aprendi mucho sobre la cultura de otros países latinos, que ya me encantaban por la lengua y la música. Sigo con un gran deseo de diminuir la distancia entre los lusófonos y los hispanohablantes, ya que tenemos mucho en común en nuestras luchas. El sueño bolivariano, de una perspectiva más pan-latina incluyendo a los hermanos lusófonos, está muy fuerte conmigo; hay un deseo fuerte que con una unión científica y cultural pueda ayudarnos a mantenernos fuertes en nuestra lucha unificada.

El sentimiento de exílio, el amor por la naturaleza y las ciências, y mi personalidad más me motivan. Yo vivo por la ciencia, vivo por mi trabajo, y por supuesto esto me puede cambiar la manera que investigo, con desventajas y ventajas. Así como las similaridades de las lenguas hacen que sea más difícil aprenderlas a la perfección, las similaridades de las realidades puede ocultar las diferencias más pequeñas. Pero también, las similaridades ayudan a empezar a comprender la lengua - estudiando poco, entiendo más español que otro extranjero, y también entiendo más de la cultura panameña por sus similaridades con la mía.

#### Translation

 Even after having left my country to go study abroad, everything I have seen is shaped by my Brazilian perspective. Born in the North Zone of Rio de Janeiro, the only child of a single mother (and a journalist!), from an early age I was impacted by the injustice that affects nature and human beings. My passion and curiosity for all things living led me to desire a life dedicated to science. The value my family places on education, as well as the great efforts of committed teachers, opened doors for me so that my desire could materialize.

I left Brazil with the desire to acquire skills and experiences that would not only enrich my life, but make me a better scientist in service of Brazilian nature, bringing the knowledge from abroad and teaching the next generation. It has broken my heart to see the inequality that exists not only across the very steep, unclimbable without proper equipment, social cliff in my hometown, but also at a global scale. For a while, I have struggled with homesickness, and feelings of exclusion created an aversion to much of what originates in WEIRD (Western, Educated, Industrial, Rich and Democratic - or the Wealthy Ensuring Inequality by Raiding the Developing?) societies. Maybe I have given white nationalists a bit of a reason to be afraid of "reverse racism", as I am much faster to trust people from the global south than europeans and north americans, and have multiple times openly expected the worst from them.  Eu lembro da sensação de tristeza por não ter olhos azuis, de olhar os estrangeiros como pessoas mais interessantes do mundo, e da frustração por não ter tido as facilidades que meus colegas estrangeiros tiveram. Sendo uma mulher branca brasileira, de classe baixa, eu sempre tive expectativas muito altas pra mim, e essa sensação só piorou com o choque cultural e a xenofobia que eu encontrei na América do Norte. I've found my chronic feeling of inferiority is also due to internalized racism. I feel I need to be specially extraordinary to feel like I am as good as my white counterparts that went to good schools. This disparity is much lesser with other latin american people, so I tend to feel more comfortable with them.

Thankfully, having met such WEIRD people that have treated me and my culture with respect has helped me overcome that bias over the years, and it's much less of a toxic voice in my head as it used to be. Ahora, yo realmente creo que como latinos, necesitamos allies en países ricos para que nuestra lucha tenga frutos - solos, es más difícil vencer enemigos fuertes y poderosos.

Already in Quebec, I studied biology and mathematics, and received an elite education that of course changed my way of seeing nature, and even my city and my fellow countrymen. It's still hard to live in a society so different from my own, but I understand the need to stay in Canada and study at an institution like McGill, especially at a complicated political moment in Brazil with the takeover of the extreme right.

Viviendo fuera de Brasil, también aprendi mucho sobre la cultura de otros países latinos, que ya me encantaban por la lengua y la música. Sigo con un gran deseo de diminuir la distancia entre los lusófonos y los hispanohablantes, ya que tenemos mucho en común en nuestras luchas. El sueño bolivariano, de una perspectiva más pan-latina incluyendo a los hermanos lusófonos, está muy fuerte conmigo; hay un deseo fuerte que con una unión científica y cultural pueda ayudarnos a mantenernos fuertes en nuestra lucha unificada.

El sentimiento de exílio, el amor por la naturaleza y las ciências, y mi personalidad más me motivan. Yo vivo por la ciencia, vivo por mi trabajo, y por supuesto esto me puede cambiar la manera que investigo, con desventajas y ventajas. Así como las similaridades de las lenguas hacen que sea más difícil aprenderlas a la perfección, las similaridades de las realidades puede ocultar las diferencias más pequeñas. Pero también, las similaridades ayudan a empezar a comprender la lengua - estudiando poco, entiendo más español que otro extranjero, y también entiendo más de la cultura panameña por sus similaridades con la mía.

## 20/01/2024, Sat : 21/01/2024, Sun - Piriatí & Ipetí

### Essay 2

*What surprised you about the visit? Did anything challenge your beliefs?*
- I did not expect the people to be so focused on carbon as a major mode of subsistence. I think this can be concerning, as there is still the urgent need to regenerate the landscape in a way that it shelters biodiversity, and the need to provide better nourishment and financial stability for the people.

*Did the experiences of visiting reforestation plots, meeting project participants, and/or getting a small taste of how much work is involved in planting trees expand your perspective on this project? On reforestation and carbon offsets more broadly? If so, how? And if not, why do you think that might be the case?*
	I did not expect the forest plots to be that intensely managed, and the difficulties of active regeneration in such depleted soils. It made clear why active regrowth is so expensive, and it does not seem to me like something that should be the first line of action as far as reforestation goes.

*In what ways did your ideas, opinions, values, and/or aspects of your personal history act as a lens or filter through which you experienced the trip?*
	I am concerned about education and health coming from a well-educated and healthy background. I understand that the need to diversify a diet may not look as urgent to people that culturally are accustomed to an american-style diet, and that the possibility of higher education may not be as accessible to people that historically have relied on their land for a living. There is a delicate balance between the cultural aspect and needs of subsistence agriculture, but also the opportunity and need to diversify sources of income and support independence of the community in a changing world.

En los dois países, todo depende de estruturas muy más grandes que nosotros. Hay mucha emphasis en lo que la gente puede y quiere hacer, pero al fin, las decisiones del gobierno local y de los países desarollados son cruciales a lo que se hace con cada cocobolo en Ipetí, o en Amazonas. We can hope and try very hard, and do our best to make sure the nature is protected and people are provided for, but in the end it all will come down to who is in power and what do they do with that power.

A president required the Emberá to leave their original land because a dam would be built and flood the place. Out of the options given, they preferred to settle in Ipeti and Periatí. There was conflict with campesinos that were already in this area. Now, their ancestral land has not been flooded and is not inhabited by the Guna.

I really think it would be very doable to execute a project with high rez Planet data on active reforestation plots going back to 2016.

### Agroforestry
There were some fruit trees like plantains, guayábana, y mandarina, as well as fiber palm that is used for artisanía. However, there was more emphasis on carbon and coffee as the source of livelihoods of people. There was still cattle pasture, and for the people a cow is insurance - at any moment it can be sold and they have some safety. Also, the difficulty of transport (not everyone has a car, and that's far away!) makes it hard for people to be financially independent and commercialize in their own terms.

### Carbon Offsets
- Faltan técnicos que vayan a la tierra a ayudar a planear el proyecto.
- The river helps, but the soil fertility is the main limiting factor. As they arrived on land that had been very used by cattle and mechanized rice, it was quite poor in nutrients. Up to 20 years fallow was needed to fully recover the land.
- The separated monocultures will most likely become timber. <mark>I wonder how these active reforestation projects are carried out in other parts of Latin America and the Tropics.</mark>
- In the end, this seems like a long-term investment for the peoples which is a better use of land than cattle farming, but it is not quite sheltering biodiversity. However, it has been unclear to them, and they seem to speak of it as a forest regeneration project.
- The longevity of the project relies on many external factors, such as incentives to keep mature forests standing. Also, <mark>incentives for the kids to study so that they don't need to be desperate about making money to send their kids to school.</mark> This will also rely on local institutions and partnerships with schools and other capacitation opportunities for the Emberá.
- Cata brings up very well that this is a very different effort from what happened in Agua Salud, which is more of a restoration project with the end goal of forest regeneration. Catherine Potvin and Jeff Hall have worked together on planning the plots. Katie reminded well that Jeff Hall said "monocultures grow better", which is also why this was deliberately done this way for a carbon uptake perspective. Lady said herself that "what matters to Catherine is the carbon uptake".

I'm amazed at how quickly the forests can grow, and it makes me think of regrowth modelling projects in the short term and <mark>a comparison of active vs passive reforestation plots.</mark>

### Dependency on external policies

I pointed out to them the inevitable slow in carbon uptake, and what would happen then once the sequestration rates slow down.
They mentioned:
- **Hipoteca**: they can mortgage not the lands, as they're indigenous, but the trees, as they gain inherent value.
- **Financial incentives to maintain standing trees**:  There can be pay from the local government, as well as foreign governments (the same northern European countries were mentioned)
In the end, to maintain this forest will also depend on them **no longer relying so much on extractivist activities to make a basic living and maintain their relationship with the forest as a cultural one**, which goes through **education and youth empowerment**. There has been some talk about the lack of quality of Panamanian universities, and this strengthening of institutions is crucial for this to happen. I am an outcome of science outreach initiatives and science Olympiads, as well as good teachers in small universities, and I realize that my current privileged position as a scientist for my country has relied on politics, so that is also the case for these kids that often do want to grow to be scientists and lawyers. The few that managed to do so (like the Emberá lawyer that was mentioned, or Lady, a biologist herself) can make a difference. Unfortunately, all this relies on something much greater than our sphere, as it always does. **Maybe it is also the role of STRI and McGill to open doors for education for indigenous peoples, as has happened with Lady,** who started this by taking a field study course with Cat Potvin.

### Culture
I am concerned about how much of that performance was more staged and touristy than a spontaneous thing. When asking a girl about where she was from, she mentioned she travels back and forth as "all her family works with tourism". So, how different would all this have been if Catherine Potvin was Catarina Pontes, and <mark>how is it going to change as Lady takes over the leadership of the carbon offset project? </mark> Lady mentioned she is more focused on the social aspect and Catherine has done more of the "brain work", so I wonder how that will change with her leadership.

The kids also felt abandoned - "when are you coming back?"
They did not understand who we were and what we were doing there, and that could have affected them emotionally.
The kids did not know what the songs meant. There was disconnect with their own identity.

The dogs were in bad shape. The people looked short, but reasonably healthy.

There is also internalized racism within people from latin american origin on their own latinhood and the more indigenous parts of their own peoples.
 
### Salud
El centro de salud es muy bien puesto y bien cuidado. La gente allá parecia satisfecha, y los trabajadores son buenos.

## 19/01/2024, Fri - pre-Ipetí

Social science data takes longer to collect, so what we are doing is more of a superficial exercise on it.

A **field diary** is similar to what I had been doing so far, but with a bit more space to reflect over your position in relation to your research, biases, and feelings.

> Human geography is a branch of anthropology or etnography.

**People are allowed to lie.** Prioritize people's agency, as after all they owe you nothing. That is another reason why it takes time and experience to learn how to properly conduct this research.

It is hard to know how people perceive you, but it is an interesting thought exercise to reflect on the aspects of you that can affect the way you perceive and react to things or the way that you are perceived. 

**Reproducibility** -> Depends on the goal of the research goal. Some papers will be exploratory. When the results are expected to be used in a standardized way, there is a standardization of questionnaires and research methods, and as much care as possible is spent on making sure these questions are perceived similarly by the study participants. **Member-checking** is a practice to double-check preliminary results with key knowledge holders in the community. Robustness is also assured by an iterative process of data analysis.

> There is no way to have completely unbiased social science - or even natural science.

### Emberá

Originated from the Brazilian Amazon, immigrated up thousands of years ago. Their culture is more similar to Amazonian peoples than the Guna, for example.

**Tierra colectiva (collective tenure)** -> not at the level of comarca, but recognizes the rights of indigenous peoples that live there.

The Emberá settle near rivers. In Ipetí there are other indigenous, and there are other Emberá in other lands. They have been relocated there after a hydroelectric dam.

**Land tenure** -> regulation of land ownership, access, and use. Land in Ipetí is owned by everyone, but is managed by a specific household. This way, people can't sell the land to an outsider - you can only sell to another Emberá. Land was established in 1975 but the title was only recognized in 2014.

![](https://i.imgur.com/0J0a7c5.png)

There is a gradual transition away from subsistance agriculture.

It is interesting to compare Piriatí and Ipetí and what we are told in both villages, as they are both Emberá but with different landscapes - [[Sharma 2016 - A comparison of influences on the landscape of two social-ecological systems]]

As it usually is, the Ipetí land is a visible green area among a very modified landscape. *What an awesome place to ask about change in diets with forest change!*

The offset project came from a desire to conserve the forests for a cultural reason.

### Ipetí reflection assignment

#### How do I feel about the upcoming trip?
I feel curious. I have never visited an indigenous community or an agroforestry system, and it's going to be interesting to visit both this weekend. I am excited about the chance to sit and chat with interesting people, but intimidated by the whole setting of visiting and being perceived as a researcher. I like having long conversations with people, but I've never had one in which people have expectations about the interaction. This adds a whole extra layer of pressure that I've never experienced so I'm unsure how it's going to go, and how it'll feel.
#### How do I feel about carbon offsets? 
In an ideal world, in which they were accurately priced and correctly implemented, it'd be a great idea. However, I believe the price of carbon is too low to truly disincentivize pollution, and with things like the payment for the mere maintenance of mature forests or trees that are planted but never reach maturity, or the planting of dense wood monocultures, ends up either not being a true solution to the climate crisis, or a disservice to conservation in another way. I understand Jeff's argument that "if the problem isn't solved in 30 years, we're screwed" but I don't really think the effort is helping much today, if at all. Carbon taxes, on the other hand, seem better implemented and to truly disincentivize pollution.
#### Are there ideas, opinions, values, and/or personal experiences that might influence the way I experience this trip? 
Physically, I am probably to be perceived by people as a white north american woman. My tattoos may stand out, and the snake is not a well-liked animal in general, so I wonder whether the one on my arm will be an issue. Also, I may be getting sick so I may wear a mask, which could also deter people from speaking to me and make conversations more difficult.
I am anti-religious, which can cause discomfort with evangelical missionaries and churches that often are around indigenous groups.
Being Brazilian may be an advantage, as it is a generally well-liked country due to its football and carnaval fame. Also, I am extroverted and generally have an easy time approaching and connecting with people of different backgrounds.
As a biologist and conservation enthusiast, I also have historically have a hard time dealing with situations in which people harm wildlife.
#### How might they bias my experience, and what can I do to mitigate that?
I can try and avoid having conversations around religion. Also, I need to remind myself that it is okay to keep a distance and not necessarily make the most out of everything since there is a whole lifetime ahead to have this kind of interaction and it is okay to miss out on some things to make sure everything goes well.

## 18/01/2024, Thu - Social Sciences Talks

Our TA Ariana is an architect!

### Cultural exchange
**Baile Congo en Colón.** We saw some people on the way to Colón that were dressed in costumes, on speed bumps, dancing and asking for money. It is a pre-carnaval celebration (and also at another time of the year). It's super interesting that it was a dance done out of spite against the Spaniards - they wear patched clothes to show how they would get only the leftovers from the elite, and the dance displays a conflict between white and black people. They paint their faces black and wear crowns to mock the status that the white men would put themselves on. Also, some people dress up as devils to represent the spaniards (a fight of good vs evil).
**The típico baile of Panama** is a nice chill dance similar to forró. Típico from Costa Rica looks like carimbó mixed with gaúcho clothing, it's quite interesting. It's nice how latinos truly dance their traditional dances and enjoy them.

<mark>I am thinking of writing a summary of the history and significance of Brazilian carnaval to present its beauty to foreigners, and make a cross-comparison with other regions of Latin America.</mark>

Also, it's interesting how much of the biodiversity and nature in Brazil inspires national pride and national art. I was reading a tweet on how ufanist nationalism is a part of far-right ideology, but <mark>I would like to write about not a blind "patriotism", but a true love and appreciation for your nation's culture and art and nature </mark>, and THAT'S what is valuable about Brazil, and our Latin siblings. Tom Jobim and all the music about nature is great example of this. Take away our biodiversity, our carnaval, our art, and the flag will mean nothing. Also, the culture and the nature unites us with the rest of Latin America, while a blind nationalism only enforces meaningless borders.

[Self-Determination: A Perspective from Abya Yala](https://www.e-ir.info/2014/05/20/self-determination-a-perspective-from-abya-yala/#google_vignette)

<mark>I am curious as to how the Guna people of Panama influenced indigenous movements across Latin America.</mark>
#### Helicopter science and Smithsonian in Panama

A major downside of English as a scientific language is that regardless of the fact that it is an "easy" and already widespread language, it does give an inherent major advantage to anglophones, which already have way too many advantages to begin with.
- Whole can of worms. <mark>What should be the neutral international science language?</mark>

Another added pressure to global south researchers is the added pressure that we have to share with our own communities and give back what we got. Global North researchers get to think of themselves and their career, while we do carry a significant extra load of being aware of the global inequality that exists and how hard it is to navigate it. Also, we have a harder time standing up for ourselves, showing our abilities, which is easier for Global North researchers.

Only 3 years ago all documents started being available in both English and Spanish at STRI!

One major advancement is the appointment of Dr. Oris Sanjur as director of STRI, the first Panamanian and first woman on the position. Also, over time, more partnerships with Panamanian research institutes are happening, although due to the recent tensions with the US there is still resistance from local scientists. Over time, the relationship with local institutes becomes more horizontal.

> If the immediate social benefit outweighs ecological benefits, the activity will go on.

Remembering yesterday's conversation with MC where she mentioned the different attitudes of indigenous peoples regarding the forest - weighing benefits and costs.

### Microbiota and epiphytes - Lilisbeth Rodriguez-Castro 

*Zamia pseudoparasitica* - the only strictly epiphytic gymnosperm!

**Phyllosphere** - all that plants cover and surrounds them.
The **microbiota** depends on many factors, including position in the forest strata and climate.
They have ecological function (disease control, defenses, nutrient acquisition, stress tolerance) and can benefit their hosts (besides pathogenic microbes).

**Diasotrophic bacteria** -> they fix nitrogen. proteobacteria and cyanobacteria can both do it. <mark>There is a question whether nitrogen fixation that happens outside the roots can also benefit plants.</mark>

*What is the bacterial community composition on the leaves of this epiphyte in Panamanian protected areas?*
- One of the places chosen to answer this question was Santa Fe! Also Palo Seco and El Cope. The biggest population of this plant is in a mining region and they could not go there to sample it.

Data collection was done on wet and dry seasons. They collected information on temperature, humidity, and lighting on each sample.

A study was done comparing the microbiota in the neo and paleotropics, and there were similarities.

### Panama Canal Zone - Marixa Lasso
An anthropologist and historian raised in Panama. MC is a big fan of her.

[[Cuartos]]
Related to the podcast recommended by MC, Radio Ambulante, on La Zona of the Americans in Panama. The disdain of Americans in regards to Panamanians and the degree of the segregation was palpable in the interview with the american kid raised in La Zona.

The Zona was densely inhabited before the railway and canal was built, and people were made to relocate. It is not well known how people felt about the initial announcement of the canal construction. However, the relocation was not necessary - many villages were only minorly flooded, or not flooded at all. **The removal of people at few months' notice was a deliberate effort to remove Panamanian presence from the canal area.**

It is hard to find registry of what these cities looked like before they were abandoned, as the photos represented what the government wanted - big trains, big canal gates.

**Public health became an excuse for racism** -> under the excuse of "indigenous peoples bring diseases", they were made to leave from the areas where the white people wanted to inhabit. Makes sense from the disdain in the talk of the american guy that said that "before the US that was all a swamp with nothing but mosquitoes and indigenous people"

At the time there was a lot of influence of other countries too, mainly the French. But after the early 20th century, it became a smaller, "perfect" version of an american village in the middle of the jungle.

After the canal construction, there was the municipality period, in which there were both american and panamanian mayors. However, they tried to defend the rights of the people against the interests of the canal company, and then were removed so the company had complete control over the canal.

**Gorgas** was a doctor responsible for combating yellow fever in the canal region. There was a big debate on whether the region should be inhabited or not, and he strongly defended that people should inhabit the area and thought it was unlikely that Americans would settle.

**The myth of the native hut** -> the idea that technology and the tropics don't mix. gold miners came spreading once again the belief that natives were dirty and lazy. The huts, however, were connected and integrated with the railway.

Another myth is the idea that the tropics were not good places for democracy, but some pioneer republics were founded in the Americas. Panama abolished slavery in 1851, before the US. Americans were racist towards black Panamanians (shocker)

There is also an idea of the tropics as a place without history, that just absorbs and repeats what happens outside. It is important to fight against this misconception and remember that republic was expanded in the americas much before in many european states.

*Roosevelt once was asked about the Panama Canal. His answer was a simple "we just took it".*

It is important for small nations to exercise their influence and sovereignty.

**Countryside schools are not necessarily bad schools** -> Connects nicely to what was being discussed today, with the Brazilian Northeast being simultaneously the poorest and best educated region. Culture, teacher quality, all of that makes a huge difference.

**Contrast between the two sides of the fence** -> There is only perfection if another side of the fence is in misery. In the Southeast in Brazil, there is a large mass of extreme poverty and a few ultrawealthy, which is not as much the case in the better educated northeast.
The pattern of pushing natives into impoverished ghettos repeats throughout history.

### Citizen Participation - Gabriela Rogers

She has felt mostly frustrated and powerless because while trying to fight for issues such as garbage maintenance and water supply, local politicians can have people "tricked" by fancy words, abandoning the local communities and seeing people as ignorant.

**Fight against extractivism** -> the fight has been going for a while (around 90s), but over the past couple of years it has been made national and more powerful. The protests have been against mining in general but also the contract of "Proyecto Cobre Panamá".
A company transferred an inconstitutional concession to mine to a Canadian company around 2007. The government intended to renegotiate the contract with the same company, with the intention of trying to make it look better, but the contract never went to public bidding (licitação) so the contract easily remained inconstitutional. In 2023, the contract was being renegotiated again, and the companies were not extracting minerals yet, but only starting to set up infrastructure.
Most people in Panama didn't even know there was mining going on here!
In the beginning, only people who joined the movement were environmentalists and people in the neighbor communities near the mining companies.
It was a big powerful company, so for this to work out, they'd need to get the whole country to uprise.
She made instagram posts in the beginning against the company, and as soon as the posts would go live, the links would disappear, as the companies were managing to denounce and take away from the internet anything that was attacking them.
They thought together that *the way to get the message to Panamanian people was to draw parallels with the Canal Zone apartheid and American domination.* Once the contract was approved, everyone in Panama joined and took the streets.
They were in the online groups "Sal de Las Redes" to try to get people to protest in real life, beyond the networks. They wanted to organize protests in front of major government buildings but it was impossible due to police repression, so they started with protesting in the streets, and millions of people joined, calling for mining and other social issues. Not everyone in the street was an environmentalist, as some people were protesting for other issues in Panama.
They had full time jobs and were exhausted by daily planning and promoting protests, and the fear of exposing themselves on national TV, as there was pressure from interviewers for them to end up saying that they did not want to say.
They tried to put them against other groups that were also organizing protests and get them to say something to calm down the protests. They picked words to absolutely not say to avoid misunderstandings, and still journalists with bad intentions could publish the news in a way that made things look more desirable to the companies.
They were paranoid and scared.
In Panama, mining is constitutional, so they needed a moratorium (a delay in execution of mining activities) in order to prove that this mining activity is inconstitutional. This divided the social groups, as some wanted to go on to press for complete ending of the contract, and some wanted to wait for the supreme court to rule the inconstitutionality of the contract.
It was sad to see the division of the groups. In reality, the leaderships disagreed and would fight, and the only thing they had in common was that they did not want the contract, so it was not a perfectly harmonious union as it may have looked like on TV.
This contract had been an issue for so long, and environmentalists were shocked to see how quickly did the issue get resolved as the contract got repelled.
Politicians were shocked as well - many were baffled that they managed to be so successful and tried to investigate to see if there was someone very powerful behind the movements, and found nothing.
One member of the parliament said they would vote for whatever they wanted, and for her feeling powerful was shocking, as an activist she never thought she could have true influence and be heard.
It is hard to have so many important things to push through while also dealing with stress, exhaustion, and fear.
The group was very tense, and fights between them did happen. People died, and one of the activists that she knew lost his eye while covering the protests (taking pictures, writing). She was sad but so enraged that she thought, now there is no backing out, and we can't lose this.

Reacting with violence is an act of resistance, and expected, if you are being treated with violence. However, in their case, it was not strategic, and what really made sense was to put people in the streets and make them feel safe in the protests. Still, no matter how peacefully you protest, you will always get repression.
The smallest the town, the harshest the repression - in Panama repression was lesser than what happened in Veraguas, where people got attacked with tear gas for peacefully protesting. In smaller towns, protest leaders were more afraid 

**Do you see Panama as an outlier in Latin America in political engagement and social awareness of the population? What can other Latin countries, given our diversity and common struggles, learn from the Panamanian experience?**
Panama is an outlier as we saw results, but there was really no guarantee. Chileans also collectively rose, and still haven't got the constitution that they wanted. Also, not even in Panama they know if the company will go away. We could have done the exact same thing and not gotten the same successful result. One crucial factor is that Panama has elections coming next May. They knew the politicians wanted to be well seen and they used that - they printed politicians' faces and put them everywhere, to make the issue against the politicians personally, instead of just the government in general, so they felt like they had to bend to the people's will. Also, there was a call to *nationalism and sovereignty*, which fired people up.
In comparison with Colombia - protests can last too long and then people get tired and abandon them. It was complicated to control the narrative, and that's why they stopped giving interviews to the media, as there was no control of the narrative. Also, the attempt to divide the people (put some groups as bad and others as good) was risky, as well as trying to avoid putting only one leader that could be brought down easily, and make sure that this issue was happening around the whole country. If this had happened, the protests would've definitely had lost energy.
Wealthy people sent infiltrated youth to the protests with a covered face to fight.

**Who are these people and what makes you and the others activists? What causes certain people to lead movements, and how can we make that work in other places?**
She worked for years in the biomuseum, and that made her realize that the value of Panama is not in the mining, it's in its biodiversity. In Panama, sometimes there's trash around, there's no water, and no other activities, so some of the few things that people can enjoy is nature - parks, waterfalls. So it's the only thing that people feel that is their own and they feel like they should be proud of it. Also, education and information has a lot to do with it.
Before the contract was deemed inconstitutional, she went to the COP in Dubai, funded by NGO Climate Reality Project (started by Al Gore) to send youth leader to these places to try to make goals more ambitious. She got to represent Panama as a negotiator. She was worried the Panamanian government would not have let her go, as they could take her badge away. Thankfully, they didn't know she was going. It was a completely different environment from the activism battleground.
There were power dynamics that did not allow her to really speak what she wanted to - the whole dynamic was controlled by the US, China and the Arab countries. Latin American countries had little space to be heard.
Progress is very slow. We need more unity in Latam.

**Far-right - are you concerned about the rise of hyper nationalism in Panama?**
Not concerned about far right rise in Panama. She feels that the nationalism right is something pontual, more specific, that is needed in certain moment to engage the people, but should not engrain to strengthen the far right in the long term. There are right wing parties, but they are not a big threat to the country. If nationalism was a big problem in Panama, the protests would have exploded earlier.

<mark>Maybe the way to encourage latin american unity and activism is in having nationalism be attached to nature and culture of our countries, as we share so much of it.</mark>

### Resilience and Sustainability - Ana Spalding & Dayana Agudo Atencio

Dayana is a chemist. Ana Spalding did economics, master's in marine policy (where she took a marine ecology course), and did a phd at UC Santa Cruz in environmental policy (a true interdisciplinary program - mixing social and natural chapters). She was a prof at Oregon State doing public policy. It is hard to fit somewhere when you're interested in both natural and social sciences. There's many people interested, but few paths to do that.

[Karen Holl - Restoration Ecology](https://envs.ucsc.edu/faculty/index.php?uid=kholl)

There is more emphasis on human-environment relationships right now due to multiple factors. Climate change has definitely made this a hotter topic, but other things like social media may have made that more evident too. However, advances in this area have been made up to 25 years ago.

- What are the drivers of change?
- What are the strategies of adaptation?
- What are the desired resilient outcomes?

There is a resilience postdoc fellowship!

The Smithsonian Science Education Center is involved.

**Resilience definitions** -> There is a questioning of the need to return to a previous state - this may be impossible, so we're looking for alternate stable states.

**Cannot oversimplify the drivers of change** -> "humans are evil and overpopulation is the issue!" Some people don't have agency and can't choose, so it's not all people. Not everyone in this world can live the way I live.

- She is looking for a social-ecological vision for research in the tropical eastern Pacific.

> "Instead of big science questions, I am driven by solutions" - Ana

The knowledge you search for is driven by **your question** - from then, you look for who you need to work with. *You don't need to know the social sciences themselves, but you need to know about them so you know who you need to contact.* This rings true as right now I feel like I have a ton of questions that I don't really know how to ask them. Also, I didn't even know about the existence of human geography before this trip, so there's a lot I need to learn still, and I don't know what I don't know, so that's a bit overwhelming.

> If you have that drive, design your project around a real world question. - Ana

**Policy windows?** -> Where in policy is there a gap for the science to enter? What decisions are being made in which your science would make a difference?

**How to tradeoff the need of time to do science and the urgency to get solutions** -> policy is passed without scientific backing frequency. It is necessary to have meetings with decision makers to understand what materials do they need to get information passed.

**What is a policymaker?** -> A person that makes decisions in an organization (government or multilateral organization like the mercosul or the UN) that are binding, in some degree, to its members.

A big issue in sharing data is to make sure it is in a cleaned format to be shared, and in a relevant platform.

In order to improve communication, be **intentional**: who are you trying to communicate with, and why? Be clear to yourself on where you are and where you want to go. Also, remembering to **listen** is important.



## 17/01/2024, Wed - Project Day


### Overview of ongoing questions

- Does biodiversity loss affect stability similarly in coral reefs as it does in tropical forests?
- How are the Amazon reefs affected by deforestation?
- How does the Amazon and Atlantic forests affect fisheries in the Brazilian coast?


### New interests

**Human Geography** -> A whole research field examining the relationships between people and their environment. Addresses exactly my intended expansion from ecology. Working more on this would also allow me the opportunity to explore my desire to work on communication (not only journalists get to talk to people for their jobs!).
 
> "Ecologia sem luta de classes é jardinagem" - Chico Mendes

**Coral Reef Ecology** -> The overlap between community ecology and species coexistence in coral reefs and forests is super interesting, which would be a cool avenue to explore my interest in marine biology. Also, the effects of deforestation on marine ecosystems through river flow is interesting, as well as aquaculture and fishing. Maybe I don't need to be restricted to terrestrial ecology.

I am rethinking my role as a scientist. I planned on being a modeller working on young forests, but I may see myself more as a landscape ecologist working on human-environment interactions, degradation and restoration, in the tropics, across ecosystems, using both quantitative and qualitative methods, primarily as a quantitative ecologist collaborating with social scientists, and dabbing into social science (primarily environmental policy and human geography) as much as I can.

### Project Ideas

#### Fellowship Proposal
Good opportunity to investigate the old interest of Javier Sanchez-Galán and myself into the relationship between forest degradation and human nutrition. Depending on the cost, could investigate how does human nutrition quality change depending on whether a community is surrounded by healthy old growth, disturbed old growth, new growth, or fully modified landscapes.

#### Ipeti Report
I am curious about how much the Emberá people still rely on the forest for their livelihoods. How does forest degradation or protection affect them?

MC mentioned how there are conflicting views - they realize that cattle farming will damage their ability to grow medicinal herbs, but they need the cattle to subsist today, and have little option. In the end, the short-term benefits outweigh the long-term benefits.

**Tragedy of the commons** -> the idea that once a good becomes common, it is more prone to exploitation because short-term individual benefits outweigh long-term collective benefits. [Has been contested by Elinor Ostrom.](https://www.aei.org/articles/elinor-ostrom-and-the-solution-to-the-tragedy-of-the-commons/), the same person who came up with the [[Ostrom Framework]].

#### Course Final Project

- comparacion dentre relacion de comunidades agroforestales y comunidades aquaculturales, o ganaderia y pescado. como la gente vive de la tierra y el bosque y la gente que vive del mar, las diferencias y similaridades
- que come la gente en areas de degradacion diferente. como cambio de uso de tierra cambia la diversidad alimentaria y salud de dieta
- comunicación y educación y su impacto en relación a cuestiones que envuelvan livelihoods - la gente mata al jaguar por ignorancia y necesidad

MC mentioned I should talk to representatives of the communities rather than the people themselves, to get a broad sample of many communities and different perspectives with less conversations and interviews. This can be community leaders, scientists, company heads.

##### People with overlapping interests:

**Dineilys**
- ganado y agua y uso de tierra
- educacion y corales
	- coral bleaching y el niño
	- edad aproximada de los corales ya estabelecidos
- diferencias de comunidades en copa de arbol y understory (murcielagos)
- como el reconocimiento de los murcielagos que están polinizando la parte de arriba y que se sabe de su historia natural.
- relacion del nutriente del suelo y los arboles

**Cristina**
- migrantes y danos ambientales
- credito de carbono y livelihoods

**Analida**
- climate change y climate action

**Katie**
- opinión de la gente en relación a la naturaleza

## 16/01/2024 - Agua Salud

### Hydrology
It was interesting that he began talking about forest sponge effect rather than carbon uptake, biodiversity, and other ecosystem services.

The Panama Canal is an obvious reason - there has been concern over planting trees that soak up water during rainy season and release it during dry to keep levels of the gatun lake.
After the 2016 expansion, there has been more shutdowns because more water is needed and there are issues with pastureland around. He did some calculations that showed that if the whole basin had been cleared and made pasture, the gatun lake dam would have broken during the rainy season, which would have been a disaster for the canal.

<mark>I wonder why he said forests are not as efficient a solution for water management, and that they should be conserved for wood value and biodiversity instead.</mark>

Forests in Panama have different influences on rainfall as Amazon does, evidently because of the size of the isthmus (a short drive of less than two hours and you go ocean to ocean!). The water that is transpired in the forest rains in the Pacific most often.

70% of trees planted in Panama are teak. It has good commercial value.

Storm chasers go measure the flow of water on storms and how that's different depending on the ecosystem.

### Forest Ecology
- African tropical forests are more dominated by a single species.
- It is harder to do research in Africa than here. Jeff has worked in central Africa for 20 years and has felt a large gap between tool availability there and here.
- Political instability is an issue to establish long term plots in tropical areas.
- My model does not incorporate the time between abandonment and regrowth, truly. Only the time when the satellite can identify regrowth, and anything before that is still considered pasture. Looking at this distinction in Agua Salud could be interesting, and using it to validate my model at least for pasture sites.

There is also a concern with regards to whether there should be a fixed payment per hectare for carbon offsets or a yearly increment payment. The former is currently preferred due to reduced costs in maintenance (nobody needs to go there to keep measuring the trees), but as new and better biomass products come out, there will be free ways to monitor carbon accumulation. This, however, is another concern as forests will be most valuable at around 15 years old and continuously lower in value as they reach 30 years old, which would lead to turnover in plots. If young trees are cut and left to die, all the carbon goes back to the atmosphere anyways, and the whole effort is wasted.

### Major takeaways

It seems like there is good room for collaboration here. Agua Salud has a similar plot in the tropical dry forest on the other side of the country, and he is doing interesting long term studies with economic viability, as well as the effect of the understory, and passive vs active reforestation, from a pure as well as applied science perspective.

Jeff brought up how wars and conflict are a consequence of environmental collapse. Scientists studying Rwandan resource management predicted the genocide based on when the situation would become critical. With the upcoming climate crisis, things are likely to become worse.

## 15/01/2024, Mon - Huerta reef snorkeling

We worked on coral identification, benthic relief, and  used interesting methods to randomize sampling.

Coral ID was done by dropping a 1m long bar with 5 markings on it. The bar was to be dropped randomly in a zig zag pattern around the reef. Corals touched by the bar to be IDd.

Benthic relief was measured with a chain of known length that was dropped on the reef, and then beginning to end was measured. Enough to get a rough measure of terrain roughness (ha ha)

Also, to measure cover, we put a square on the reef to see the percent cover of different types (algae, CCA, dead coral, living coral, sponges). Overall ineffective, but made much better by the use of AI!

They use [TagLab: A CNN based image segmentation tool oriented to marine data analysis](https://github.com/cnr-isti-vclab/TagLab/tree/main). My immediate reaction was that there MUST be a Python package for this because there is no way I am learning to use GUI for a specific tool unnecessarily. However, a lot of the data cleaning is done manually (segmentation done by the algorithm needs to be fixed), not unlike collecting training data for land use classification. At some point, there is always some sort of manual data collection happening; nothing can be 100% automatized!

### Coral Reefs

<mark> I am curious about the Amazon delta reef system </mark>, and how it is affected by the forest. Also, the freshwater barrier opens a possibility for an interesting study on a marine barrier, and the sister species Sotalia guianensis and fluvialis and how they evolved across a salinity gradient.
### Coral reproduction

**Coral spawning is timed abased on light spectra cues given by the full moon and the sunset.** Once the full moon is up, and the setting sun is at the expected angle for each specific species, they spawn within 15 minutes of each other. Studies have been done to shade coral during spawning time, showing they needed the correct lighting cues.
Main method of reproductive isolation is timing. When timing overlaps, they develop other methods to inviabilize fertilization.
Some coral species produce sperm and eggs at the same time. Other species will have each colony release only eggs or only sperm.
Corals can be **spawners** or **brooders**. Spawners need to time perfectly the release of eggs and sperm so there can be fertilization in the water, while brooders release already fertilized larvae.

#### Settlement
Corals settle in CCA (crustose coralline algae), calcareous red algae that are essential for reef cementation.

Two individual larvae of the same cohort, after they settle at the same time in very close spots, can fuse and become a chimera. About 5% are chimeras.

Conspecific negative density-dependence: Do corals also tend to settle far away from their parent, like trees?
- Few ongoing studies! Unsure if corals tend to avoid their own species rather than other species (heterospecific negative density-dependence).
- On healthy reefs, monospecific stands are rare.

<mark>How do strategies differ between shallow and deep water corals?</mark>

<mark>How does remote sensing of coral reefs work, from space and from water-surface drones?</mark>

Corals seem understudied! I guess I was wrong to assume that the field is oversaturated.

### Personal reflections

Doing science in Latin America is reminding me of the possibilities I've missed out on by being in North America. I am truly grateful for the opportunities I've had, and I recognize my open doors are the result of lots of hard work by myself and many others and even more luck, but at the same time it is painful that to be this privileged, I had to leave Brazil, and that people like me became biologists in a place where the profession is undervalued, with a president who destroys all that has to do with conservation and science.

## 14/01/2024, Sun - Seaweed Farming

Note: the sky here is absolutely beautiful, and these nighttime seascapes would make stunning astrophotography.

### Construction

The mayor mentioned how beaches are protected and houses cannot be built within less than 20 or 30 m from the sea. However, we are sleeping in a house a few steps away from the sea. I have a feeling we have been very excited about something illegal.

### Education

-   On connecting with Daniel on Thu 11/01/2024, we talked about education and its role in forest conservation, as well as livelihoods. This seems to be part of every successful conservation project, like the TAMAR in Brazil - where turtle fishermen were given jobs in ecotourism and taught the importance of turtles to the ecosystem to the tourists instead of killing them - and the jaguar conservation project in Panama, where camera traps were installed in campesinos' properties so they could see the jaguars in their land and relate to them. I would be curious to gather stories from other successful ecological awareness projects and what they have in common across ecosystems.

Also, <mark>I am curious about the difference between the attitudes of fishermen across both oceans on sea turtle and shark fishing</mark>, and what that means for the populations of these two animals.

### Gloria Batista: Seaweed aquaculture and indigenous peoples

![](https://i.imgur.com/yNvrIu9.jpg){width="30%"}

Very exciting to see an older generation latin american female scientist being a leader in her field.

Mapping in her era was extremely difficult. Daviken and her both believe that using paper maps can be beneficial (and in her case, drawing the maps yourself) for understanding of geography. <mark>Mapping seagrass and different types of coral reefs is harder to do on satellite than manually.</mark>

![](https://i.imgur.com/loJloRU.jpg){width="50%"}

Gloria and her husband are the first people to plant marine algae in Central America. He worked on an oil refinery, and at that time there was a large oil spill. The worker of the refinery met the marine biologist Gloria to try to protect the environment and they've been married for 25 years. They wanted to recover what was damaged from the spill.

She started developing a macroalgae project. Now they sell marine algae to Europe. The company has existed for as long as they've been together.

\[\[Ecosystemology\]\] is a book she introduced to us.

At some point, the library they built was destroyed by the American soldiers during the Panamanian invasion.

There is a division of labour in seaweed farming - women prepare the seeds, men plant them into the ocean. They can be planted with low water, but with sea level rise it can become too deep for the algae and generates tall waves.

In Colón, people sell dry algae to be consumed as drinks. They produce algae with indigenous peoples. The government has invited them to do projects with carbon sequestration but they don't work with it yet. They are not sure if this is a truly useful solution or if it is an attempt of governments to greenwash.

#### Guna people usage of algae for food and medicine

[Las algas brindan nuevas oportunidades a los pescadores indígenas en Panamá \| Historias de la FAO \| Organización de las Naciones Unidas para la Alimentación y la Agricultura](https://www.fao.org/fao-stories/article/es/c/1538466/)

She noticed that Guna people were working with macroalgae. It is healthy for stomach, as people were ill from hunger and constantly changing diets. She published much about the indigenous and caribbean afroantillanos usage of algae. The local inaduledi (pajé) would help classify the algae. They were used for healing as well as chants and dances. The inaduledi communicates with auxiliares that treat the ill, diagnose, practice infirmary, and attend epidemics.

There has been good documentation of how these people use land plants, but this was a new project that incorporated algae.

**How is the market for these algae, and do the same people also work with sustainable agriculture and/or agroforestry?** - The Guna people mainly live in islands so they are very reliant on the sea. They have been moved to the land due to sea level rise. Historically they lived on land, but the Spaniards expelled many of them to the sea. However, there are still some on land and some in Colombia.

Panama is the first country (at least in Latin America an the Caribbean) that have started a program to move communities due to climate change

I'm remembering a really cool [study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3835452/#:~:text=The%20Kuna%20Indians%20who%20reside,least%20on%20their%20death%20certificates.) I read with regards to the Guna people and heart disease, back in the 1990s. The study showed that the Guna originally had no heart disease issues, and as they moved to the city they started developing heart disease issues.

Algae can be an interesting food supplement - the guna of san blas (guna yala), that consume algae, are taller and more robust than the guna of bayano. The difference can be attributed to diet or physical conditions.

New skin for burns can be made from algae.


## 13/01/2024, Sat - Sea cucumber aquaculture

We visited an aquaculture facility near Colón. The company, PanaSea, collects sea cucumbers from the seagrass during their egg-laying season, which is 4 days before every full or new moon. I appreciate the idea of a project that works on commercialization of a natural product, while also working on the restoration of ecosystems through mangrove seedlings and reintroduction of sea cucumbers into the depleted seagrass.

It was interesting to learn how mangrove seedlings can choose where to settle by controlling their buoyancy. One more point on corals and plants and plankton having more choice than we'd give them credit for.

It was really disappointing to see the presentation by a French masters' student that had no results and spoke as if he did, with terribly insignificant plots. It was, however, an interesting opportunity to converse with Jarrod on keeping expectations high and toxicity low in academia by providing feedback when it's warranted while never assuming malintent.

### Snorkeling

The beach has the most coral skeleton that I've ever seen. It's incredibly shallow with few waves. Seabirds are either small andorinhas or large pelicans, no seagulls or albatrosses to be seen. I'm sure there's medium sized birds somewhere.

Seagrass bed was beautiful, with interesting round algae (Penicill) and colourful fish living within it. Coral reef seemed surprisingly degraded.
Absence of:
- starfish
- large crustaceans
- sharks
- turtles
- jellyfish
Little presence of:
- small crustaceans
- schools of fish
Plenty of:
- fire coral
- non-schooling like damselfish and butterflyfish
- dead patches
- bleached coral
Notable presence:
- large barracuda (at least 1m)
- large blowfish

The reef reminded me a lot of Arraial do Cabo, but with no coral-sol to be seen, and very warm shallow waters. Arraial, however, has larger reef fish and more sea turtles, and is in an upwelling zone. 
### Conversation with Carrie 
#### Random thoughts
- corals are animals, so they are not equal to trees in the sense that the larvae do have some matter of choice of where to settle. There are some interesting similarities between coral reefs and forest ecosystems.
- <mark>theoretical modelling of metaecosystem dispersal would be also nicely applied to coral reefs. Unlike large land predators, large marine predators can disperse more easily without the impedement of roads and farms.</mark>
- segmentation modelling can also be done to identify coral species in coral reefs.

#### Coral morphology

![](https://i.imgur.com/cRBFN55.jpg)

![](https://i.imgur.com/3I00QOb.jpg)

-   The corals grow in different shapes depending on the environment, like plasticity in trees. A coral can also change its phenotype depending on its lifetime.
-   Corals can hybridize into chimeras.
-   Distinguishing species can be hard. Molecular evidence and reproductive studies are conducted for the answer.
-   One "mouth" is one individual! So what looks like an individual "coral" is a colony of many little mouths bundled together, each one belonging to an individual. They are characterized based on:
    -   colony shape
    -   the sharing of walls (shared, separate, absent)
    -   Septa, costae, septo-costae \#### Bleaching and invasive corals \##### bleaching
-   They get rid of their zooxanthellae as oxygen reactive species become too much of a problem. The tissue gets discolored. It can recover if this is not long. \##### has a bleached region ever been successfully restored?
-   not yet :(((( there are efforts, a largest one done in Florida, but no reef recovered yet

![](https://i.imgur.com/7ADp4gi.png)

Percentage of living coral cover of what are coral communities.

-   corals have different life strategies - stress-tolerant slow growing, stress-intolerant fast growers, and unstable life strategies. Photogrametry is also used here to measure tree cover.
-   Disease also affects coral communities, as well as storms, temperature rise and pH. Diseases are more of a common issue in the caribbean, as it suffers from lots of direct sewage pollution and agriculture runoff (deforestation kills corals too! through sedimentation).
-   Many oil spills are also an issue around Panama.

#### Symbiosis

-   the endosymbiosis of zooxanthellae and corals provides them with food but also restricts their range based on the range of the symbiont. They can shift their ranges and shift back depending on the conditions. Also, there needs to be the ideal conditions for coral to grow. One of which is low nutrients, because where there are algae they suffer from competition with algae.
-   There's a large range of environments you can find
-   coral and symbiotic relationship with algae - do most of them do it?
    -   the vast majority of corals in the photic zone has zooxanthellae. many in more darkness do not.
-   some corals do have pigments.

## 12/01/2014, Fri - Crane day

The crane is 50m long, 60m tall. There was a lot of illumination on the top of the canopy, and the ground looked very dark when seen from the top, although the trails look well lit when you're walking through them - gives a good perspective on the light gradient and competition. <mark>I wonder what is the increase gain in information with an increase in resolution in SAR and LiDAR-measured plots,</mark> and when does the increase in resolution reach a moment that it is just too much. Say, 2cm is useless information! Where in between 100m and 2cm is optimal biomass resolution? I'd guess somewhere around 30-60m, as a large tree crown seems to easily be 15m wide.

Top-down or bottom-up dominance - evolutionary ecologists need information from community ecologists to understand what currently goes on (where are herbivores more diverse, and how does that vary in relation with producer diversity?) to then extrapolate into the past. <mark>I wonder what theoretical models have been done about this.</mark>

Bryophyte biodiversity with Mikol - it was a bit annoying to feel like I was being treated like a high schooler in the beginning, but once he understood I already knew basic plant taxonomy it was AWESOME. Got to see liverwort and red algae in a pond full of tadpoles. Held frog eggs on my hand, they look like foam but from up close are tiny tiny eggs.

Katie asked Mikol about the most threatened forest in Panama, and he said it is the dry forest as people don't recognize it as a real forest. I have a feeling this is a local phenomenon, as wet forests in South America, Africa and SE Asia are definitely very threatened. Which forests are more threatened, dry or wet? - the Cerrado deforestation has risen by 40% while Amazon deforestation has decreased by 50% over the past year - I WAS WRONG! Dry tropical forests are more threatened! To check whether that is a result of disturbance or deforestation. - [Tropical Dry Forests The Most Endangered Major Tropical Ecosystem - Biodiversity - NCBI Bookshelf](https://www.ncbi.nlm.nih.gov/books/NBK219281/#:~:text=The%20rain%20forest%20is%20not,dry%20forests%20hold%20this%20honor.)

### Panamanian history

Panamanian have pride in their fighting spirit.

**Watermelon slice incident** - one american "bought" a watermelon slice from a panamanian but did not want to pay. a huge fight started and 16 people died.

**Jan 9th is Panama Martyr Day** - around 1964 40-60 students died bringing the Panamanian flag to be hasteada in the Panama Canal area, after the US disrespected an agreement to put both flags in the area. This made the government of Panama more determined to get the canal area back from the US. The flag was taken and ripped in half. It was reconstructed and is now in a museum. There is a monument to them under the name of the red cross volunteer that was one of the leaders of the monument.

**1979** was the Carter treaty where they gave the land back to Panama. Was signed by General Turizo, who actually had consideration for the people's well being. Panama progressed after independence from the US.

**Dec 18 1989** - US military wanted to kill a panamanian general and bombed and destroyed the whole Canal zone. This was due to a part of the CIA wanting to allow drug dealing to reach the US in their efforts to emprison and enslave poor people as prison workers for crack cocaine consumption.

The president that signed the treaty with the US for independence from Colombia did not know English well, so there is a chance he did not understand he was giving away a critical part of his country. Americans lived as kings in Panamanian soil while the locals starved. With the killing of Panamanians in the 80s, people still resent the US.

**Dec 30th 1999** - US finally leaves the Canal Zone.


## 11/01/2024, Thu - Daviken/Daniel

Daviken spoke about decolonizing science - mentioned the book that Holly had mentioned before as well, \[\[Decolonizing Methodology\]\] by \[\[Linda Thuhui Smith\]\]. We mentioned the dialogue that must happen between indigenous communities and scientists, which has historically been a dismissal of the indigenous as scientists occupy their land as if it's empty (violating territorial sovereignty). The conversation was geared much towards the relationship between the researcher and the people at the targeted communities. I feel like there is space for more discussions on the role of scientists as active agents - activists - on the issues that these communities face.

Daniel was speaking as a leader of an NGO that works with social-environmental issues in Panama, ranging from gender issues to indigenous territorial sovereignty. He is a biologist, so also a scientist, but he is very involved with social work now, which is interesting. Over dinner he spoke as if he was almost less a biologist because of it? It's a sentiment I can understand, but it's interesting to see the gradients that exist between the social and biological sciences and how they overlap in different ways, and how a biologist can be so successfully involved with communities while still addressing conservation. He mentioned how some of the malnutrition that happens in Ngobe Bugle region is due to them being displaced from their ancestral land by the spaniards and having to find refuge in poorer areas which are naturally not forested. So, land sovereignty is also an issue of food security - I assume the peoples who are able to maintain their ancestral lands (which tend to be richer) and keep it undisturbed have less nourishment issues. Also connects to the Yanomami that starved after the garimpeiros arrived. Also, we talked how introduction of processed foods and refined sugars is an issue everywhere and brings addiction (like alcohol) and diabetes.

Also, we talked about respecting people's right to choose what happens through their land, campesinos and indigenous alike. We mentioned how protecting the nature is a matter of social equality. Panama is incredibly socially unequal, with an income index skewed high due to the large social gaps. This also makes medications so incredibly expensive here that people bring medications from neighboring countries and even from the US. Whenever there is poverty, nature is the first to suffer. Also reminds of the conversation with Gabriel, on the campesinos that killed the harpia and the jaguar for killing chickens. People don't have the same respect for the environment when they don't understand its value and they have food insecurity. Their work with education is likely as important as their work with agroforestry. They are also involved with Jeff Hall's reforestation project. Also, there was a lot of talk of the mining activities of gold and copper and how many of them have thankfully been closed. They were right in the middle of the mesoamerican corridor, which is also a very awesome thing, an agreement across Central american countries to assure a wildlife corridor.

I would like to incorporate a mix of both Daviken's and Daniel's talks today. Still approach my work from a researcher's lens, with the people I'm working with as aware consenting parts of the project, and also as a part of the community myself, within Brazil and LatAm, to think of how I can help support people in my region. My project proposal will definitely be more on this end of the thing.



## 08/01/2024, Mon : 10/01/2024, Wed - BCI Overhaul

Some species:
- Hura crepitans
- Ficus aurea
- Jacaranda copaia
- Dipteryx oleifera/panamensis

Low wood density ficus aster can reduce tree width when it's dry because it loses water!

**Photogrammetry** -> measuring trees (and also coral!) using photographs. Can be done with terrestrial or aerial photos.

**Tree Core** -> basically one large screw that allows you to remove one pencil-sized cylinder from the whole radius of the tree to examine its rings without cutting it down.

It is super easy to get lost in the forest.

It is interesting to observe the closeness of frugivores and how they are not very alarmed by humans. Quati follow monkeys as they go through the forest eating fruit. Both quati and monkey prefer an area of the forest that is dominated by one species of tree that is currently fruiting and a N fixer so prob full of protein (dipteryx).

Many of the flowers are purple or pink, likely to attract hummingbirds. Bats like strong-smelling flowers. Fewer yellow flowers - <mark>what does flower color say about the pollinator community?</mark>

### Bill Weislo

**Why be social?**
- Increase in productivity (biomass, not biodiversity)
- Survivorship

**Disadvantages**
- Cheaters
- + disease
- + competition

> Simpson says behavior leads to evolution. Meyer says evolution also leads to behavior change.

**Bee facts**
- Most are solitary
- Basically just vegetarian wasps
- One family can show multiple different lifestyles
- A bee can be a queen, a worker, or solitary
- Males are haploid, females are diploid, so a female can choose to have female offspring or not
- Social females invest in females, solitary females invest in males
- Dominant bees can control the amount and protein content of food given to the subordinate
- True sociality is only found in hymneroptera - social spiders aren't as interesting.

> Models can help point out the right direction but may not be realistic in and on themselves in studying the origin and characteristics of sociality. - Bill

> Ants and bees are not automata. Animals have more thought that we give them credit for. - Bill


### 50 hectare plot

Every tree above 10cm DBH in the plot is measured. It was strange to walk around with extreme concern to not damage anything. There are many measurements taken (census, mortality, DBH, aerial monitoring) which happen at different intervals, some yearly and some at 5 year intervals.

It was interesting to not only see the plot that I've read so much about, but see an eddy covariance tower, and dentrometers in real life.

## 07/01/2024 - From Arduino to BCI

- Costa Rican regeneration success is largely due to payments for ecosystem services established since the 80s.

It was cool to work with Arduino for the first time, and have some of that feeling of curious play that the pressure of academia has beat out of me. I do have a lot that I want to learn, and a bunch of opportunities that would require me a whole year off to just study if I wanted to do everything, and I am incredibly curious, but way too overwhelmed to really just take my time, slow down, and play as I learn new things without the pressure of having a specific goal to be achieved.

I'm realizing I would've enjoyed circuits and physics labs much better if they had been taught like this, and I'd be excited to try to customize things at home using an arduino.


## Monthly Report
### Research
- got NLL working properly - finished the whole process of data, from initial cleaning to running the model.
- learned about QGIS
- got back into outreach
- got into obsidian
- applied to FRQNT
### Self
It's been a good month, without many drawbacks. Overall have felt much progress and improvement.

For the coming month, would like to finish the whole chapter 1 methods, from data to model, reorganize all my notes, and get a workout routine started and going.


