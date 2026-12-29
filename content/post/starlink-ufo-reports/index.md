---
title: "Starlink Trains and UFO Reports"
subtitle: "How much information is there in a UFO report? For a fifth of the reports in 2020, I know where the UFO was."
summary: "In 2020, 19 percent of US reports to the National UFO Reporting Center were Starlink satellite trains. Because the orbits are public, I can check the reports against the sky: they come at the right hours and from the right places, and I cannot detect a corresponding increase in reports of triangles, discs and cigars."
authors: ["[Fernanda Sobrino](https://www.fersobrino.com/)"]
tags: ["curiosities", "UFOs", "measurement", "text as data"]
categories: ["Curiosities"]
featured: false
draft: false
date: "2026-12-28"
lastmod: "2026-12-28"

url_pdf: "files/Sobrino_Starlink_UFO_2026.pdf"

image:
  caption: "Starlink-type reports to NUFORC per month, 2018–2022. Vertical lines mark Starlink launches."
  focal_point: "Center"
  preview_only: true
---

*This is a note, not a paper. No causal claims are made. A PDF version is [here](/files/Sobrino_Starlink_UFO_2026.pdf).*

> There are more things in heaven and earth, Horatio,  
> Than are dreamt of in your philosophy. — William Shakespeare, [*Hamlet*, Act I, Scene 5](https://shakespeare.mit.edu/hamlet/hamlet.1.5.html)
>
> If you see a line of lights in the sky […] they are probably Starlink satellites, and not UFOs, so please do not report them. — National UFO Reporting Center, [*File a UFO Report*](https://nuforc.org/report-a-ufo/)

## 1. The question

Take the US sightings of 11 November 2019 that either the witness or the National UFO Reporting Center (NUFORC) attributed to Starlink.
In 78 percent of them, a train of Starlink satellites was overhead within 20 minutes of the time the witness wrote down.
If I leave the witnesses in the same cities, at the same hour, and give them the sky of two or three days earlier or later, the number falls to 1 percent.

I wanted to know how much information there is in a UFO report.
To check, I would need to know where the UFO was.

For a surprisingly large fraction of the reports in 2020, I do.

On 24 May 2019, SpaceX launched its first batch of 60 Starlink satellites.
For the next few nights anyone under the right part of the orbit could see a line of evenly spaced lights moving across the sky.
NUFORC, which has collected UFO reports from the public since 1974, has 127 reports of this kind for May 2019, against about 13 in an ordinary month.

Chase Cockrell, Linda Murphy and Mark Rodeghier have already answered one version of the question.
In a [2022 paper](https://doi.org/10.31275/20222681) on UFO reporting during the pandemic, they read the reports, took out the ones they thought were Starlink, and the increase in UFO reports between 2019 and 2020 disappeared.

What interested me was that one can do the exercise in the other direction.
The orbits are public.
I can start with the satellites, work out when and from where in the United States people could have seen them, and see what turns up in a UFO database on those nights.
In particular, if I put a line of lights in the sky, do I get more reports of lines of lights, or do I also get more reports of flying saucers?

And if people were reporting the satellites, why did the number of reports per launch fall from 158 to fewer than 2 by 2022?

This is a descriptive exercise.
What I can check is how accurately people report an object whose whereabouts I know.

## 2. Data

I use 37,500 US reports to NUFORC for sightings between 2015 and November 2022.
I exclude 2,066 automated magnetometer alerts that NUFORC posts alongside the reports people send in.
For each sighting I have the date, the time, the city, a shape the witness chooses from a list, and the witness's account of what happened.
NUFORC staff sometimes add a note in double parentheses.
In 2019 and 2020 a fairly common one was “Starlink satellites?”

I call a report *named* if the staff note names Starlink or the witness does.
I make one exception for witnesses who mention Starlink in order to rule it out.
The exception turns out to matter.

I call a report *described* if neither party names Starlink and the witness describes a line of seven or more lights.
The obvious problem with this definition is that people saw lines of lights before the first Starlink launch.
How often? In each of the four years from 2015 to 2018, 3.7 percent of reports met the definition.
I therefore count as Starlink the named reports plus the described reports in excess of the 3.7 percent baseline.

As a check, I had a language model read 260 accounts without the date, my classification or the staff note.
Of 100 reports I flagged, it judged 60 very likely to be a satellite train and another 24 possibly one.
Of 100 I did not flag, it picked out 2.
The group I was most curious about was the 60 accounts from 2015 to 2018 that passed the seven-light rule.
It picked out none.
I return to the limitations of this check below.

For the satellites I use Jonathan McDowell's launch log and the orbital elements published by CelesTrak, which allow me to compute the position of a satellite at a given time.
I have 67 Starlink launches from May 2019 through December 2022.

## 3. A clock made of orbits

The natural thing to do is to plot UFO reports around launch dates.
Of the 20 days with the most Starlink-type reports, two are launch dates.
The day with the most is 5 March 2020, with 66 reports.
SpaceX had last launched a batch of Starlinks 17 days earlier.

There are two sunsets relevant to someone looking for a satellite in the evening, the observer's and the satellite's.
In the interval between the two, it is dark enough on the ground to see the satellite and the sun is still shining on it.
The same thing happens in reverse in the morning.
Which part of the country gets a pass in that interval changes from one night to the next.

For each launch I take the following 45 days, divide the contiguous United States into one-degree squares, and every two minutes ask whether a satellite in that orbital plane could be high enough in the sky, in sunlight, with the observer in darkness.
I add up the minutes for which the answer is yes and call them window minutes.

This tells me when a satellite in a given orbit could have been visible from my house.
It leaves open the fairly important question of whether there was a satellite in that part of the orbit at the time.

For twelve nights I have orbital elements dated within three days of the sighting.
I can then compute the position of each satellite and ask whether at least eight from the same launch were in view from the witness's city within 20 minutes of the reported time.
This is how I get the 78 percent in the first paragraph.

## 4. Results

I get five results.

First, Starlink accounts for slightly more than the entire increase in UFO reports in 2020.
There were 5,406 reports in 2019 and 6,066 in 2020, an increase of 660.
My estimate of the number attributable to Starlink goes from 373 to 1,160, an increase of 787.
Reports of everything else fell by 127.
I get the same result Cockrell, Murphy and Rodeghier got by hand.
In 2020, 19 percent of the reports in the database are of one company's satellites.

The much larger increase in UFO reporting took place the year before.
Between 2018 and 2019 the number of reports went from 3,123 to 5,406.
Of the 2,283 additional reports, my estimate attributes 371 to Starlink, or 16 percent.
I have very little to say about the other 84 percent.

Second, the reports follow the orbits.
The least demanding test is the hour of the day.
In 82 percent of the named reports the sun was between 6 and 30 degrees below the horizon at the time of the sighting, against 46 percent of other reports in the same months.

A harder test is whether the witness was in the right city at that hour.
Of the named sightings at night in the first two weeks after a launch, 55 percent fall inside a predicted window for the witness's city.
If I rotate the orbital planes so that the trains pass over the wrong part of the country, the 55 percent falls to 9.

On the twelve nights for which I can locate the individual satellites, the share of named sightings that coincide with a train ranges from 44 to 88 percent.
Moving the date by two or three days and keeping the hour and city fixed gives 1 to 41 percent.
The comparison in the opening paragraph is for the night of the second launch.

In the daily data, an additional hour of predicted visibility for a batch less than six days old is associated with 2.5 times as many Starlink-type reports.
I shifted the visibility calendar at random 500 times and re-estimated the same regression.
The median estimate is 0.8 and one of the 500 exceeds 2.5.

The individual orbits also explain what happened on 5 March.
The most recent launch was 17 days earlier and it was the wrong launch.
The batch that fits the 66 reports went up on 29 January, 36 days earlier.
The 60 reports on 16 April fit the batch launched on 18 March, 29 days earlier.
Some batches spent five or six weeks parked in a low orbit before moving up and were still visible as a train well after the next batch went up.

Third, what happens to the flying saucers?
I take the unflagged reports, exclude any that mention Starlink, and look at the subset classified as structured craft, including triangles, discs and cigars.

Going by launch dates, there is some suggestion that people report more of everything.
For the nine launches before August 2020, reports of structured craft average 3.5 a day in the two weeks before launch and 4.1 in the six days after.
Random dates produce a ratio at least this large 11 percent of the time.

Using the orbits, the estimate is almost exactly one.
The additional hour of visibility associated with 2.5 times as many Starlink-type reports gives 0.97 times as many reports of structured craft, with a 95 percent confidence interval of 0.78 to 1.20.
I can also hold the night fixed and ask where in the country the reports came from.
Under the track I get 1.21 times the expected number of named reports and 1.01 times the expected number of unflagged reports.

The exception is launch day itself, when unflagged reports are up 56 percent.
The increase is as large in the rest of the country as it is near the launch site in Florida.
One possibility is that the satellites just after release and the rocket stage look like a single object.
A rule that requires seven lights will do rather badly with one.

Fourth, the timing of the decline is awkward for the most obvious explanation of it.
SpaceX put a sunshade on every Starlink satellite in the launch of 7 August 2020.
By then most of the decline had already taken place.

The six launches from November 2019 through April 2020 had between 30 and 236 reports each in their first two weeks.
The next two launches, on 3 and 13 June, had 13 and 15.
The break in the series is in the six weeks between the April launch and the first one in June, two months before the first full batch with sunshades.

Anthony Mallama and Jay Respler [measured the brightness](https://arxiv.org/abs/2303.01431) of the satellites at the altitudes at which they wait and climb.
They find little evidence that the sunshade did much at those altitudes.
A change in the angle at which the satellites flew relative to the sun, on the other hand, dimmed them by almost two apparent magnitudes.
I have not been able to date the change in orientation precisely enough to put it in those six weeks.

There is one change I can date.
On [15 May 2020](https://nuforc.org/2020posts/), NUFORC reported a backlog of about 1,800 reports, attributed much of it to Venus and Starlink, and asked people to please stop sending in sightings of both.
That is almost exactly halfway between the two launches.

Fifth, NUFORC staff became much less likely to label a Starlink sighting as such.
Before August 2020, NUFORC staff named Starlink in 93 percent of the reports I attribute to it.
In 2021 the share was 24 percent and in 2022 it was 13 percent.

May 2021 is a useful illustration.
SpaceX launched five batches that month.
NUFORC staff labelled 12 reports as Starlink.
In another 92 reports somebody described a line of lights and nobody named Starlink.
At the pre-Starlink rate I would have expected 15.

Even allowing for the missing labels, the number of reports per launch falls from 158 before August 2020 to 12 in 2021 and fewer than 2 in 2022.
And there is a small change in what the witnesses who do mention Starlink have to say about it.
Before August 2020, 16 of 97 mentions were denials.
In 2022, 26 of 85 were.
By the end of the sample, almost a third of the people who wrote the word Starlink in a UFO report did so to explain why it wasn't Starlink.

## 5. The lockdown

There is an obvious problem with having the two largest days in the data fall in March and April 2020.
Perhaps people were at home looking at the sky.

From 15 March to 31 May 2020 there were 1,044 reports of things other than Starlink, against 904 in the same period in 2019.
That is an increase of 15 percent.
The numbers for the same weeks in 2015, 2016 and 2017 were 1,108, 937 and 907.
Whether 1,044 looks large depends a good deal on which spring one has in mind.

The comparison I prefer is within the spring of 2020.
I split the 78 days in half by predicted visibility.
On the 39 days with more visibility there were 13.7 Starlink-type reports a day, against 4.2 on the other 39.
For daytime sightings the corresponding numbers are 2.7 and 2.5.

I cannot rule out a small effect of the lockdown on reporting.
What the lockdown alone has some difficulty explaining is how people picked the right nights.

## 6. How large is this compared with a rocket?

A rocket launched at dusk has much the same advantage as a satellite.
The sun has set for the people watching it and is still shining on the exhaust plume.

I took the 241 orbital launches from Florida, Vandenberg and Wallops between 2015 and 2022 and counted UFO reports of any kind in the surrounding states on the day of the launch.
Of the non-Starlink launches, the 24 at twilight averaged 6.9 reports above the daily mean of the preceding two weeks.
For the 152 at other hours the excess was 0.6.

On 22 December 2017, the day a Falcon 9 went up from Vandenberg, there were 66 reports in three states that ordinarily had 2.4 a day.
That is as many reports in three states as I get for Starlink in the entire country on its busiest day.
On 7 November 2015, NUFORC staff attributed 219 reports to a single Navy missile test off California.

What distinguishes a satellite from a missile for the purposes of this exercise is that the satellite comes back.
Nine launches account for an estimated 1,426 reports in fourteen months.

## 7. Caveats

(i) I rely heavily on the judgement of NUFORC staff, who knew when the launches were and whose propensity to annotate a report changed considerably over the sample.
The excess of unnamed descriptions and the agreement with the orbits give me some confidence that the early peak is real.
They give me considerably less confidence in its exact size.

(ii) The blind reading was done by a language model following written instructions.
The model and my rule are both reading the same prose, so their agreement is a weaker check than the one using the orbits.
I would still like to see a person repeat the exercise.

(iii) The blind reading puts the share of trains in the unflagged group at about 2 percent, with an interval of 1 to 7 percent.
Some of what I am looking for is therefore in my comparison group.
I would have difficulty detecting a spillover smaller than about a fifth of the response to the train itself.

(iv) I have nine early launches, their visibility windows overlap, and the two largest days fall in the spring of 2020.
The event study around launch dates alone does not distinguish the actual dates from random dates in the same period (p = 0.15).
Most of what I learn here comes from knowing where the satellites went after launch.

(v) I use city coordinates, have no data on cloud cover, and occasionally come across a sighting for which the time appears to be off by twelve hours.
A predicted window is an opportunity to see a train.

(vi) I observe only what NUFORC posted, in a copy of the database that ends in December 2022.
I know when NUFORC asked people to stop reporting Starlink.
I have no measure of how many people obliged, or of how many reports NUFORC received and decided against posting.

## 8. What I take from this

How much information is there in a UFO report?
About the whereabouts of the UFO, quite a bit.

The time and place people give NUFORC are good enough that I can pick out a batch launched on 29 January from the reports of 5 March, by which time SpaceX had launched another one.
And the response is fairly specific.
I can trace the path of the satellites in the reports of lines of lights.
I cannot detect a corresponding increase in reports of triangles, discs and cigars.
To the best of my knowledge this comparison using the orbits has not been made before.

For anyone working with these data, Starlink presents a slightly inconvenient problem.
In 2020 one has to take it out because it accounts for a fifth of the observations.
By 2021 one can no longer do so by searching for the word Starlink.

I have a better answer to the question of where the reports came from than to the question of where they went.
The satellites got fainter, people had time to learn what a satellite train looked like, and the organisation collecting UFO reports asked them to stop reporting it.
All three would produce a decline in the series I have.

There is a small irony in trying to measure sightings this way.
The better people get at identifying a flying object, the less likely I am to find out that they saw it.

---

### Method notes

**Reports.** Public mirror of T. Renner's NUFORC scrape, with events through 22 December 2022. I use sightings through November 2022 for which a US state is recorded and exclude 2,066 MADAR alerts. NUFORC restricts redistribution of the reports, so I reproduce no witness narratives here.

**Flag.** Staff note or witness account naming Starlink, excluding witness denials, or a line of seven or more lights. For the aggregate estimates I subtract the 2015–2018 baseline of 3.7 percent from the share described but unnamed. Blind reading of 260 reports.

**Orbits.** Launches from the GCAT launch log. First published orbital elements for each of 67 launches from CelesTrak, with later elements for 2019 and 2020 from Internet Archive copies of CelesTrak files. For the visibility windows I require a sunlit satellite in the orbital plane at an elevation of at least 25 degrees and the sun at least 6 degrees below the horizon. Individual passes computed with SGP4 for twelve nights.

**Statistics.** Poisson regressions of daily counts with day-of-week, month and year effects. Placebos use random dates, time shifts of the visibility series, rotated orbital planes and visibility maps from other nights.

**Sources read.** Cockrell, Murphy and Rodeghier (2022), [“Social Factors and UFO Reports”](https://doi.org/10.31275/20222681), *Journal of Scientific Exploration* 36(4), 641–656. Mallama and Respler (2023), [“Roll Angle Adjustment Dims Starlink Satellites”](https://arxiv.org/abs/2303.01431), preprint. Tyson et al. (2020), [“Mitigation of LEO Satellite Brightness and Trail Effects on the Rubin Observatory LSST”](https://doi.org/10.3847/1538-3881/abba3e), *The Astronomical Journal* 160, 226. NUFORC, [website update of 15 May 2020](https://nuforc.org/2020posts/).
