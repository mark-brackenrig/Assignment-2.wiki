# Topic Ideas

As you are all aware, we need to come up with some topic ideas. Please contribute in the following Markdown format:

      ### Topic Area (for example 'Aviation')
      #### Open/Closed Data Sources
      * list of data sources and link to loaded sample (eg: XYZ API...)

     #### Possible Research Questions (eg: Can we reduce waiting times at airports through more efficient queue systems?_
     * list of questions

     #### Other Considerations
      Please include your thoughts on why this data set, opportunities for further research in this topic, technical opportunities etc.


***
To get us started, Mark has found some APIs which can help us come up with ideas:
* https://www.computersciencezone.org/50-most-useful-apis-for-developers/
* Google Maps API: https://developers.google.com/maps/ to be useful, this would need to be combined with other data, but I have found it can come in very useful.
* Twitter API: https://developer.twitter.com/en/docs. 
* Transport NSW Data : https://opendata.transport.nsw.gov.au/documentation
![](https://opendata.transport.nsw.gov.au/themes/open_data_portal/logo.png)
* 
***
***

# Proposed Topics
Summary: Aviation, Sports and Gambling, UK Food Risk Intelligence, Titanic Revisited, Social Impact of Utility Disconnection

## Aviation
### Open Data Sources
* Total of 56 different APIs here: https://www.icao.int/safety/iStars/Pages/API-Data-Service.aspx. I tested this out and it is free to create an account and query it, but I think it may take a bit of work to query entire tables.
* Flightstats API: https://developer.flightstats.com/products. I havent tried to query this one yet.
* Flightaware XML: https://flightaware.com/commercial/flightxml/pricing_class.rvt you need to pay for this, however it appears that there may be some good data here.

### Possible Research Questions
* Can we predict flight delays from weather data?

***
## Sports Gambling
### Open Data Sources
* https://the-odds-api.com/ - Sports odds from the UK and Australia
* https://football-api.com/ - API of football stats

### Possible Research Questions
* Can you build a reinforcement learning algorithm that predicts sports mispricing?

***
## UK Food Risk Intelligence
### Open Data Sources
* FHRS UK Govt Hygiene Ratings (500k+ records) http://ratings.food.gov.uk/
* UK Census 2011 https://www.ons.gov.uk/census
* National Statistics Postcode Lookup (inc. demographic field) https://data.gov.uk/dataset/national-statistics-postcode-lookup-uk
* Weather https://www.metoffice.gov.uk/climate/uk/data
* RASFF (European Food Safety Alerts) https://ec.europa.eu/food/safety/rasff_en

### Closed Data Sources
* predictHQ (Event data) https://www.predicthq.com/

### Possible Research Questions
* Predictive Modelling: The FHRS have a program to visit every food establishment from 6 months to 2 years. If you can predict which food establishments are likely to fail an audit, these can be scheduled earlier. This smart scheduling would reduce the number of food borne illnesses (approx 200k cases per year in the UK).


***
## Titanic Revisited
### Open Data Sources
* Titanic dataset

### Possible Research Questions
* The titanic dataset is a classic dataset in data science. The ship sunk in the late evening, it is likely suspect people were located in their cabins. There isn't feature generation regarding distance from cabin to the 18 lifeboats (geospatial features). Is it possible to produce a better accuracy than anyone else in the world?

***
## Social Impact of Utility Disconnection
### Data sources
* Raw survey data for prior Cut Off reports (2004, 2008, 2012) - source: PIAC, (loading a sample now)
* Raw survey data for current Cut Off report (2018) - Source: PIAC not released yet, permission being sought 
* Census and other demographic data - source: [ABS](https://datapacks.censusdata.abs.gov.au/datapacks/) 
* Published Cut Off reports (2005, 2009, 2013) - source: PIAC (eg: [Cut Off III](https://www.piac.asn.au/wp-content/uploads/13.04.14_final_report.pdf))
* Media coverage (2005, 2009, 2013)- source: various
* Current and planned legislation for availability of power/water - source: various, including PIAC
* NSW Power prices - source: tbc

### Possible Research Questions
* Can we predict the key reasons for being cut off from power and water under hardship?
* What evidence can we provide to drive policy change?

### Other Considerations
#### Why this data set?
A **powerful story** to tell with **immediate real-world application** and potential to drive policy change.
A range of opportunities for further research projects.

#### Angles for analysis and validation of findings
* Incidence of disconnection, profiles of people who get disconnected and the circumstances around their disconnection.  Also consumer challenges and retailer responsiveness around gaining re-connection.
* Look for correlations between reported barriers to paying power and water bills, available support systems for those in hardship, subject demographics.
* Compare survey demographics against figures published by ABS.

#### Interesting points for discussion
Social and political responses to Cut Off report findings.
Consider whether we can rely on the validity of 2016 census data given the issues with its collection
Comparison to findings of similar international research. eg: [Cut Off - Ottowa](http://ottawa.ca/calendar/ottawa/citycouncil/hrssc/2004/10-07/ACS2004-CPS-EFA-0003.htm)
 
#### Technical opportunities
A statistically significant data set with a good selection of variables
Joining disparate data sets
Analysis of unstructured data

#### Contacts for expert advice
Direct access: advocacy (PIAC), ombudsman (EWON) 
Indirect access: policy makers (Dpt of Energy), community and not for profit organisations and a range of energy retailers.

#### Background / related info

DX: info about [energy consumption peak](https://aws.amazon.com/summits/sydney/on-demand-17/) watch 5 min from 23:10 to 28:10 

DX: gov does have some [data](https://industry.gov.au/Office-of-the-Chief-Economist/Publications/Pages/Australian-energy-statistics.aspx#) but only at a summary higher level grain 

MA: information about Power of Choice
* [AEMC report on the possible](https://www.aemc.gov.au/sites/default/files/content/7e8958df-f12b-42e2-aa7e-998ebf62a0cb/Investigation-of-existing-and-plausible-future-demand-side-participation-in-the-NEM-%28Futura-Consulting%29.PDF)
* [AEMC report on efficient price signals to consumers](https://www.aemc.gov.au/sites/default/files/content/7ae614fc-309d-4855-a453-76c01a6dcdd4/Investigation-of-the-efficient-operation-of-price-signals-in-the-NEM-%28PricewaterhouseCoopers%29.PDF)
* [Power of Choice (PoC) main page](https://www.aemc.gov.au/markets-reviews-advice/power-of-choice-stage-3-dsp-review) https://www.aemc.gov.au/markets-reviews-advice/power-of-choice-stage-3-dsp-review
* [Overview page of PoC and it's follow-up activities](https://www.aemc.gov.au/our-work/our-current-major-projects/power-choice) 

MA: [Gamification in energy sector](http://energyconsumersaustralia.com.au/projects/foresighting-forum/) Click on the presentation by Rebekah Russell-Bennett from QUT.

***

## Hotel Reviews in Europe
### Data sources
* https://www.kaggle.com/jiashenliu/515k-hotel-reviews-data-in-europe
* Trip Advisor
* Twitter

### Possible Research Questions
* Can we understand the impact of negative reviews on a hotels business
* Can we identify identify malicious reviews

### Other Considerations
#### Technical opportunities
* good mix of structured and unstructured data
* large dataset
* lots of missing values
* geospatial, temporal elements
