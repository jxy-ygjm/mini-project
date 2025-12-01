# DS105A (2025/2026) - ✍️ Mini Project 2

![](figures/banner.png)

**Date:** 12 November 2025

**Author:** Xuanyang Ji [(jxy-ygjm)](https://github.com/jxy-ygjm/)

This project is part of the [LSE DS105A Autumn Term 2025/2026](https://lse-dsi.github.io/DS105/2025-2026/autumn-term/course-info.qmd) course and aims to answer the question: **"Where are the areas in London with poor transport connectivity?"** with data from the [TfL Journey Planner API](https://api.tfl.gov.uk) and the [ONS Postcode Directory](https://data.london.gov.uk/dataset/postcode-directory-for-london-exp5p/).

## 📌 DECISIONS, DECISIONS, DECISIONS

To answer the question, I made the following choices:

1. **Reference point**: Oxford Circus
2. **Locations**: NW3 1NG, W14 8DG, NW4 3AF, SW16 6SH, EN1 1BA, CR0 6DY, IG7 4EH, BR2 8BF
3. **Time period**: 
    - 2025.12.03: 08.30, 22.00
    - 2025.12.06: 08.30, 22.00
4. **Connectivity indicators**:
    - duration
    - total cost
    - legs
5. **Other**: 
- Time parameter: Arriving
- Structure of database
    - Table: journey_info
        - id
        - duration
        - legs
        - totalCost
        - zonePass
        - firstTransport
        - weekday
        - peak
        - postcode
    - Table: postcode_info
        - postcode
        - distance
        - north


**Reason for choosing reference point**
- Oxford Cicurs is one of the busiest and most central node in London, having 53.18 million entry and exit in 2024 ([Station Usage Data](https://crowding.data.tfl.gov.uk/Annual%20Station%20Counts/2024/AC2024_AnnualisedEntryExit_CrowdingPublic.xlsm)). This shows that investigate this point will cover many people's transportation experience.
- It is the one of the major employment centre ([Mayor of London](https://www.london.gov.uk/sites/default/files/caz_spg_final_v4.pdf?utm_source=chatgpt.com)) and also one of the famous shopping centre ([Visit London](https://www.visitlondon.com/things-to-do/place/5042973-oxford-street?utm_source=chatgpt.com)). So investigating it can cover both visitors and workers’ transportation.

**Reason for choosing locations**
- These location do not represent some meaningful landscape, instead, they are directly choosing from ONS postcode CSV
- These location are select mainly based on their distance to reference point (Oxford Circus)
    - NW3 1NG, W14 8DG: about 5 km to Oxford Circus
    - NW4 3AF, SW16 6SH: about 10 km to Oxford Circus
    - EN1 1BA, CR0 6DY: about 15 km to Oxford Circus
    - IG7 4EH, BR2 8BF: about 20 km to Oxford Circus
- These location are also selected by dividing the location of the point, they are in North/South direction of the Oxford Circus
    - North: NW3 1NG, NW4 3AF, EN1 1BA, IG7 4EH
    - SOuth: W14 8DG, SW16 6SH, CR0 6DY, BR2 8BF
- Note: London Bridge is only a point for me to investigate the structure of API request, it will not be used in the data analysis, so this part do not include the reason for choosing it.


**Reason for choosing time period**
- I choose the time in Wednesday (03 Dec. 2025) and Saturday (6 Dec. 2025). 
    - I choose Wednesday and Saturday because I want find pattern of change in connectivity in weekday and weekend. In Monday and Friday, people usually travel back/to their weekend, so the pattern in these two days may not be significant. Wednesday can be a good representation of weekday as this is in the middle of a week. Saturday is a good representation of weekend, as in Sunday, some people may also travel back to work.
    - I choose these date because I want to set a date that everyone can see my data again. I found in these two days, there are no large delay or discruption of public transport.
- I choose the time at 08.30 because this is one of the busiest time for transport, invesigating it can know the connectivity in peak time.
- I choose the time at 22.00 because this is a time where transport is not so busy, investigating it can know the connectivity in off peak time 
- In this project, peak only count for time (peak within a day). I do not regard weekend as off peak. this is because even in weekend, people usually use public transport in 08.30 more than 22.00, "peak" is just a term to define this difference passengers of public transport within a day.

**Reason for connectivity indicators**
- I assess connectivity using three measures:
    - Journey duration: time for journey, which care by most transporter
    - Journey cost: economic accessbility barrier
    - Journey complexity (legs): covenience of the journey
- Poor connectivity is indicated when a journey has high duration, high cost and high complexity
- I use comparative analysis rather than absolute thresholds, this is because the aim of this project is to find whether the North London or South London have a comparatively poorer connectivity, using comparatively analysis is enough

**Reason for other**
- Time parameter:
    - I choose arriving because I want to find the transport for typical workers, arriving at 08.30 is a reasonable for many workers to go to the company. 
    - It is also reasonable to set arriving in 22.00. In this time, many people are at home, showing that the transportation is not too busy at this time.
- Structure of database
    - postcode: point to investigate, primary key in postcode_info, foreign key in journey_info
    - Table: journey_info
        - id: priamry of the table, unique
        - duration: I keep this column because I think duration time is an important measurement of connectivity
        - legs: I keep this column because number of legs shows the complexity of the journey, which is also a sign of connectivity
        - totalCost: money spend can be a great sign for connectivity
        - zonePass: as totalCost may correlate with zone pass rather than distance, I add this column to test my hypothesis
        - firstTransport: use to show difference of transport method in North and South
        - weekday: people may have different transport patern in weekday and weekend
        - peak: people may have different transport patern in peak and offpeak
    - Table: postcode_info
        - distance: distance to reference point can be an important influence to connectivity
        - north: whether the point is at north/south of reference point can show different pattern


## 🤖 AI usage

In this project, I use AI to better construct the step for analyse. At the begining, I feel very confused about the project, and I use it to help me construct a clearer definition for connectivity and investigate what type of data I need to collect. I then also use AI to help me solving some issue for programming, for example, creating subplots and stripplot.

[Claude Link 1](https://claude.ai/share/422b9728-79c7-47d5-8c68-75d5f303cc1e)

[Claude Link 2](https://claude.ai/share/2c23ae39-dde5-433a-904c-8f09318f0767)

## 🔩 Technical Implementation

![](./figures/data_science_workflow_2025_vertical.png)

This program is mainly curiosity-driven. I start to investigate the difference of pattern of connectivity in north and south London and collect data to explore it. I then clean and transform the data and in [NB03](NB03-Exploratory-Data-Analysis.ipynb) start to investigate it.

In NB03, I get a great data for compare different connectivity for north and south London. But for the correlation between distance and total cost, I found my data is not enough. I then go back to [NB02](NB02-Data-Transformation.ipynb) to collect data for zone pass and then get a great result. I also made a hypotheses that the bad connectivity in south London is due to transport by bus, I then re-collect data and prove this guess may be true.

## 📊 Insights & Visualisations

**INSIGHT 1: North London has better connectivity compare to South London in multiple indicators (journey duration, journey cost, journey complexity)**
![](figures/fig02-distribution_of_connectivity_direction.png)
- In this project, we regard connectivity as three indicators: journey duration, journey cost and journey complexity. 
- As we can see in the diagram, except 3 outliers in journey time and 1 outlier in journey complexity, in North London, the performance is significanly better. They have lower journey duration, lower cost and lower legs needed.
- Therefore, we conclude that North London has better connectivity compare to South London

**INSIGHT 2: Point Using Rapid Transit As First Transport Shows Good Connectivity**
![](figures/fig08-disribution_of_connectivity_transport.png)
- In the diagram we can find that all point with rapid transit as first transport type shows a great connectivity, i.e. low duration, cost and complexity
- This result may seems to be usual for duration, but not so intutive for cost (bus price usually lower)
- When we look the third diagram, the issue seems solved. We can see that most of bus journey have more legs compare to rapid transit. This means bus may hard to reach destination directly, need more transfer, and thus higher cost

## 📝 Reflection

In this project, the main thing I learn is we need to investigate question with aim. For example, previously, I just randomly collect the point and do not answer question specifically, this make me find bad insight. However, when I focused on North and South London, I started to produce insight that are more meaningful.

I also learned that it is usual to recollect data, the initial guess may not be right, we can collect new data to test our hypothesis and then get a meanigful result.

If I will do this project again, I will first specify the question rather than let it so broad, so that I can target to more specific data and get insight that are more straightforward but not like commen sense.