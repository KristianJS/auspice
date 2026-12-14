---
title: "What might this winter look like without El Niño?"
description: "We re-ran ECMWF's November forecast for winter 2026/27 with the El Niño signal removed from the tropical Pacific Ocean. Without it, the negative NAO signal in the forecast disappears and global mean temperatures are half a degree cooler."
author: "Kristian Strommen"
date: 2026-12-04
categories: [research, seasonal forecasting, ENSO, NAO]
---


We are in the midst of a record-breaking El Niño, with temperatures in the tropical Pacific at [around +3.7 K above average](https://dashboard.theclimatebrink.com/#enso). This has resulted in several warnings being issued for the coming winter. Indeed, this winter's seasonal forecasts are dominated by El Niño. ECMWF's SEAS5 forecast (based on the IFS model), from 1 November 2026 [predicts](https://charts.ecmwf.int/products/seasonal_system5_nino_plumes?base_time=202611010000&nino_area=NINO3-4_rel) Niño3.4 sea surface temperature (SST) anomalies of around +3.5 to +3.8 K through December–February. It also [predicts](https://charts.ecmwf.int/products/seasonal_system5_standard_z500?area=GLOB&base_time=202611010000&stats=tsum&valid_time=202701010000) a roughly 90% probability of a negative North Atlantic Oscillation (NAO), with an ensemble mean forecast for a very strong negative NAO; this usually corresponds to a weaker, more southerly jet stream over the Atlantic. Based on existing literature on the influence of ENSO on Europe, it is natural to ask if El Niño is driving the negative NAO in the forecast ([Brönnimann, 2007](https://doi.org/10.1029/2006RG000199)).

But what effect will El Niño really have on this winter, or the year 2027 more broadly? Global warming and natural internal variability cause weather and climate to fluctuate from year to year, even in the absence of ENSO events, making it difficult to isolate the direct influence of the current El Niño from other contributing factors. Similarly, seasonal forecasts of the NAO can be affected by many things, including North Atlantic SSTs, sea ice, the stratosphere and the initial state of the atmosphere. How can we say whether or not the NAO forecast really comes from El Niño?

Ideally we would answer this question by looking at an alternative world where the current El Niño never materialised but everything else stayed the same. By comparing this to our actual world we would be able to isolate the effect of El Niño. Unfortunately, this is not possible! But this strategy *can* be implemented in a forecast. That is, we can repeat the SEAS5 forecast with the El Niño removed and look at what changes.

## Constructing an "ENSO denial" experiment

The idea is simple. We take the operational SEAS5 forecast, initialised on 1 November 2026, and run it again with one change:

- In the **tropical Pacific** (the magenta box in the figures below: 20°S–20°N, 130°E–80°W), the ocean initial conditions (temperature, salinity and velocities) are replaced by their **climatology** (over 1993-2023) at all levels of the ocean. This removes the El Niño anomaly from the Pacific at the start of the forecast. 
- **Everything else is the same as in SEAS5**: the atmospheric initial conditions, the ocean outside the box, sea ice and land.
- The forecast is fully **coupled**. The ocean is free to evolve after the start, so the El Niño could in principle grow back. The ensemble size is 50, compared to the 51 of SEAS5.

We then compare this "ENSO-denial" ensemble with the real SEAS5 forecast. The difference between the two shows the component of the forecast attributed to El Niño.

There are two important caveats to this method. 

1. While SEAS5 is a [skilful forecasting system](https://doi.org/10.5194/gmd-12-1087-2019), its forecast is bound to be imperfect, so this only gives an imperfect estimate of how El Niño is affecting the real world.
2. This method only removes the main fingerprint of El Niño, namely the anomalies in the tropical Pacific. In reality, by November 1st El Niño has been going on for months already and exerted some influence on other ocean basins. We do not remove these influences, as they are hard to estimate precisely. Thus the experiment is in some sense only examining the **direct effect** of El Niño anomalies in the tropical Pacific.

In the following, we will informally refer to our experiment as having removed El Niño, but this should always be understood with the above caveats in mind.


## Step 1: Does the denial work?

Before interpreting anything, we need to check that the El Niño really has been removed and stays removed.

![Forecast DJF SST anomalies in (a) the operational SEAS5 ensemble mean and (b) the ENSO-denial ensemble mean. The magenta box marks the region where the ocean initial conditions were set to climatology.](sst_djf.png){#fig-sst fig-alt="Two global maps of forecast winter sea surface temperature anomalies. In SEAS5 the eastern equatorial Pacific is more than 2 degrees warmer than normal. In the ENSO-denial run the anomaly inside the tropical Pacific box is close to zero."}

The El Niño warming in SEAS5 is very large: the eastern and central equatorial Pacific is more than 2 °C above normal across the whole basin (@fig-sst a). In the denial run, SSTs inside the box stay close to normal through the winter, with a slight cool anomaly along the equator (@fig-sst b). Outside the box the two forecasts look very similar, as intended. The warm North Pacific, the warm Atlantic and the cool patch south of Greenland are all still there. The Indian Ocean is less warm in the denial run. This is expected, because much of the Indian Ocean warming during an El Niño is itself a response to the Pacific. A similar effect appears to be present in the tropical Atlantic as well, suggestive of a teleconnection also to this basin.

![Niño3.4 SST anomaly from November to February. Thin lines are individual ensemble members, thick lines are ensemble means.](nino34.png){#fig-nino34 fig-alt="Line chart of Niño3.4 SST anomaly. SEAS5 stays between +3.5 and +3.8 K. The ENSO-denial members stay within about plus or minus 0.7 K, with an ensemble mean slightly below zero."}

@fig-nino34 shows the Niño3.4 index month by month. SEAS5 stays at about +3.5 to +3.8 K throughout. The denial ensemble mean starts at about +0.15 K and drifts slightly negative (about −0.1 to −0.3 K). No member gets anywhere near El Niño conditions. The El Niño does not come back during the forecast, so the protocol does what we need it to do.

## Step 2: What happens to the circulation?

![Monthly ensemble-mean NAO index (a) and DJF-mean NAO index for each ensemble member (b). Units are the standard deviation of the combined members' DJF NAO. Shading in (a) shows a 95% confidence interval on the ensemble mean.](nao.png){#fig-nao fig-alt="Left: monthly NAO index. SEAS5 and the ENSO-denial run are both negative in November and December. From January the denial run becomes positive while SEAS5 stays negative. Right: individual members of both ensembles; SEAS5 members are mostly negative with mean about −1.1, denial members spread around zero."}

We follow [Johnson et al., 2019](https://doi.org/10.5194/gmd-12-1087-2019) and define the NAO index by projecting Z500 fields onto the leading EOF of Euro-Atlantic Z500 in ERA5. The basic NAO pattern obtained this way can be seen in @fig-z500-u850. For the winter-mean (DJF) NAO:

- **SEAS5** predicts an ensemble-mean NAO of about **−1.1** standard deviations. 90% of individual members have a negative DJF NAO.
- **ENSO denial** gives about **−0.1**, essentially neutral. Roughly half of the members (52%) have a negative winter NAO (@fig-nao b).

The difference of about one standard deviation is highly significant (p < 0.001). It is also robust to how the NAO is defined. A simple Azores-minus-Iceland Z500 index gives the same answer. In this model, the negative NAO in this winter's forecast is **essentially all due to El Niño**. Note that a one standard deviation anomaly is very large in this context. Because individual members typically show a large spread in their NAO forecasts, the ensemble mean magnitude is normally close to zero when measured in units of the standard deviation of members. As a result, a ensemble mean NAO forecast of -1.1 standard deviations is likely among the strongest NAO forecasts SEAS5 has ever produced.

The monthly breakdown (@fig-nao a) adds an interesting detail. In November and December the two forecasts agree: both are negative, and the denial run is also clearly negative in December. So the early-winter negative NAO is *not* coming from El Niño, but from something else in the initial conditions, perhaps the local North Atlantic SSTs or atmospheric initial conditions ([Stockdale et al., 2015](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1002/2014GL062681)). The two runs separate only from January. The denial run then moves to a positive NAO, while SEAS5 stays negative and becomes more negative by February. This fits the idea in literature that the ENSO teleconnection to the North Atlantic builds up through the winter and is strongest in late winter ([Ineson & Scaife, 2009](https://doi.org/10.1038/ngeo381); [Jiménez-Esteve & Domeisen, 2018](https://doi.org/10.1175/JCLI-D-17-0716.1)).

The global circulation patterns tell the same story.

![DJF-mean anomalies of 500 hPa geopotential height (Z500; a, b) and 850 hPa zonal wind (U850; c, d) in the operational SEAS5 forecast (a, c) and the ENSO-denial forecast (b, d), both initialised on 1 November 2026. Anomalies are relative to the SEAS5 hindcast climatology and averaged over each ensemble (51 SEAS5 members, 50 ENSO-denial members). Black contours in (a, b) outline the two centres of action of the observed NAO pattern (dashed: Icelandic lobe; solid: Azores lobe). Grey contours in (c, d) mark the climatological 8 m s^-1^ wind, showing the main jet streams. Hatching in (b, d) marks where the ENSO-denial anomaly is *not* significantly different from SEAS5 (p ≥ 0.05, Welch's t-test across ensemble members). U850 has been lightly smoothed (3 × 3 median filter) to remove grid-point noise over high orography.](z500_u850_global.png){#fig-z500-u850 fig-alt="Four global maps comparing winter Z500 and U850 anomalies in the SEAS5 forecast and the ENSO-denial forecast."}


SEAS5 shows a textbook El Niño response (see Figure 1 of [Strommen, 2026](https://doi.org/10.1029/2026GL124949)). Heights are raised throughout the tropics, and there is a strong Pacific–North American (PNA) wave train: a deep Aleutian low, a ridge over Canada, a trough over the south-eastern US (@fig-z500-u850 a). The wave train carries on into the Atlantic, resulting in a clear negative-NAO pattern. In the denial run all of this disappears, and the North Pacific even has a ridge in place of the Aleutian low (@fig-z500-u850 b).

The zonal wind anomalies at 850 hPa are also shown in @fig-z500-u850. These are naturally consistent with the Z500 anomalies, and in particular confirm that the North Atlantic jet stream is predicted to be anomalously southwards shifted. The anomalies of 2–3 m/s may look small on the map, but they are large compared with the interannual variability here (around 1.5–2.5 m/s). Thus the strong negative NAO forecast comes hand in hand with a forecast for a strongly southward-shifted jet.


## Step 3: Surface temperature, globally and in Europe

![(a) Monthly global-mean 2 m temperature anomaly. Thin lines are individual ensemble members. (b) DJF 2 m temperature difference, SEAS5 minus ENSO denial. Hatching marks where the difference is not statistically significant (p ≥ 0.05, Welch's t-test across ensemble members).](global_t2m.png){#fig-t2m fig-alt="Top: global-mean 2 m temperature. SEAS5 stays around 1.05 to 1.1 K. The ENSO-denial mean falls from about 0.9 K in November to about 0.58 K in February. Bottom: map of SEAS5 minus denial temperature. It is strongly warmer in the eastern tropical Pacific, Canada and Alaska, northern South America, North Africa and Australia, and colder over the southern US and north-east Asia."}

El Niño also adds a lot of heat to the global mean. SEAS5 keeps global-mean 2 m temperature at about 1 K above the model climatology all winter (@fig-t2m a). Without El Niño, the forecast starts about 0.2 K cooler in November and drifts down to about 0.6 K by February. By late winter, **roughly half a degree of the predicted global-mean warmth comes from El Niño**. The gap grows over the winter because the atmosphere takes a few months to respond fully to tropical Pacific warming. Even without El Niño, however, the forecast is still well above normal. We are currently extending the denial forecast to cover all of 2027, which will allow us to estimate how much global temperatures next year will be altered by El Niño.

The difference map (@fig-t2m b) shows the familiar El Niño fingerprints:

- very strong warming over the eastern tropical Pacific;
- a warm Canada and Alaska, alongside a cool southern US, from the PNA pattern;
- warmth over northern South America, southern Africa and Australia;
- warmth over all of Africa, especially so in the north-west;
- cooling over north-east Asia and the far North Pacific.

For **Europe**, the picture follows the NAO result. El Niño makes southern Europe, Iberia and North Africa noticeably warmer in this forecast's ensemble mean. For southern Europe, SEAS5 predicts about +1.5 K against about +0.5 K without El Niño. Northern Europe is essentially unchanged, and the difference over the UK is small and not significant. In other words, the parts of the European temperature forecast most affected by El Niño are in the south, linked to the southward-shifted jet. The UK and northern Europe are warm in both forecasts.

## What this does and does not tell us

The effect of El Niño on global surface temperatures is in line with what is expected in the real world ([Trenberth et al., 2002](https://doi.org/10.1029/2000JD000298)). However, the circulation response in the Euro-Atlantic sector is less clear. What our experiment says is that the NAO signal **in SEAS5** is strongly driven by ENSO. It does not say that this is the **correct** signal, i.e., it does not say that the real world will reproduce this NAO response. 

One point here is that [Strommen, 2026](https://doi.org/10.1029/2026GL124949) employed a similar ENSO-Denial protocol over a 40-year hindcast period, albeit using a prescribed-SST model and somewhat smaller denial domain. The conclusion there was that removing the bulk of the tropical Pacific ENSO signal did not systematically degrade (or help) the NAO forecast, and the forecast often got **worse** when the tropical Pacific ENSO anomalies were included, even during strong ENSO years. In particular, there were several cases where the forecast produced a strong NAO response to ENSO anomalies but this response did not materialise in the real world. One interpretation of this result is that SEAS5 may exaggerate the magnitude or consistency of the ENSO-NAO teleconnection. 

On the other hand, the signal-to-noise paradox, which is the focus of AUSPICE, suggests that forecast signals can often be too weak compared to the real world. So we cannot rule out a priori that the NAO which ultimately materialises will be even stronger than what the forecast suggests!

For AUSPICE more broadly, experiments like this one let us identify the source of a predicted signal directly, here the predicted NAO. Once a signal can be traced to a particular driver, we can check whether the model's response to that driver is realistic. In AUSPICE we are conducting many more such 'denial' experiments in order to understand where NAO skill comes from.

We'll find out in March how the real winter turned out. Watch this space!

## Acknowledgements

The denial experiments were run courtesy of an ECMWF Special Project. Data analysis and writing for this blog was supported by Claude Opus (5.5).
