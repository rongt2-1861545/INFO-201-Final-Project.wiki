**The Effect of Importing and Exporting Food on Hunger Rates Globally**  
--- 
**Project: Hungry**  

Makenna Barton - bartonmj@uw.edu  
Jenny Rong - tianai.r.34289@gmail.com  
Ryan Huang - ryanh42@uw.edu  
Emran Nuru    

Info-201: Technical Foundations of Informatics  
The Information School  
University of Washington  
Autumn 2019

## Introduction
#### Problem Situation
>Essentially all of the human population is affected by this issue — we all consume food, and shortages and excesses seem to be common, especially in societies where food is readily available for purchase. This is because the scope of our problem is worldwide. We believe that access to healthy food as a fundamental human right should not be a contentious issue. However, a solution to such a problem would require large-scale policy changes and cooperation from many countries at once.
#### What is the problem?
>In many parts of the world, people do not have access to readily-available food and go hungry. Yet, some countries as a whole face the opposite issue in which food is gone to waste. (note to self: addressing countries as a whole entity.) For example, in America, a staggering 30-40% of food — hundreds of billions of pounds per year — is wasted, which could instead be used to feed those in need (USDA). 
#### Why does it matter?
>Access to food is a fundamental human right. Many people, however, do not have readily-available food at hand — but this problem is preventable. We believe that negligence plays a large role in the problem. When food waste is occuring in tandem with hunger, especially in the same country, a solution must exist to remedy the fact that there is extra, unwanted food that is not going to where it is most needed.
#### How it will be addressed?
>We will attempt to find the root cause of the issue by analyzing various aspects of the data such as food importation and exportation and hunger/waste statistics. We will then determine how these data interact with one another — for example, we may notice that a country with high food exports still has many individuals who starve — and will take note of correlations and draw conclusions based on our observations. Depending on the conclusions drawn, we may be able to propose solutions that address at least part of the problem.

## Research Questions
* What is the interplay between importation/exportation and hunger statistics? Do countries with high export statistics have higher hunger statistics? If so, why is that the case — why not simply keep the food for consumption?  
*
## Possible data sets
1. Food Balance Sheet. 
The data set shows the pattern of a country’s food supply and shows the source of supply and utilization. 
The features of the data including production quantity, import quantity, export quantity, feed, loses.
> source: https://www.kaggle.com/cameronappel/food-balance-sheet-europe 
> Original data fetched from: http://www.fao.org/faostat/en/#data/FBS

2. Data set from Global Food & Agriculture Statistics.
This dataset contains data for 200 countries and more than 200 primary products. The data is organized by country names, important features include product types, Area Harvested, yield, related values with units, the year of the data was collected, and then categories.  
> source: https://www.kaggle.com/unitednations/global-food-agriculture-statistics 
> Original data fetched from: http://www.fao.org/faostat/en/#data

## Information Visualizations
![Heat Map Visualization](https://github.com/rongt2-1861545/INFO-201/blob/master/images/homicidesMap.png)
*This visualization shows a heat map of the homicides internationally in 2008. In our project, we will use similar maps that show the where food is being produced globally.*  


![Bar Graph](https://github.com/rongt2-1861545/INFO-201/blob/master/images/BarGraph.png)
*This bar graph show allows the user to easily distinguish the inflation rates of grocery stores in different cities. In our project, we will use bar graphs to show a comparison of hunger/starvation rates in different countries.*

## Technical Description of Shiny Application
> Describe how your shiny app is built. How did you load data? What libraries did you use? How did you organize your code? What questions will we be answering with statistical analysis/machine learning?

## Conclusion
>strengths and weaknesses of project, main lesson learned, future work someone could pursue after looking at our project.

## References 
1. https://www.usda.gov/foodwaste/faqs

## Appendix 1: Data Dictionary
### Undernourishment dataset:
|Variable Name|Description|Data Type|Measurement Type|
|-------------|-----------|---------|----------------|
|Entity|name of the countries(a total of 166 countries and regions)|String|Nominal|
|Year|years(from 2000 to 2016)|String|Nominal|
|Prevalence of undernourishment (% of population)|the percentage of polulation in the countries who are undernourishment(unit is %)|Double|Ratio|

### FAO Export and Import dataset:
|Variable Name|Description|Data Type|Measurement Type|
|-------------|-----------|---------|----------------|
|Area|name of the countries(a total of 166 countries and regions)|String|Nominal|
|Value|amount of the import/export money of the countries in 2017, the unit is in 1000 $|Double|Radio|
|Element|defines whether the currency value is for import or export|String|Nornimal|

## Appendix 2: Reflections
* Makenna:
* Ryan:
* Jenny:
* Emran:

## Appendix 3: Use of Envisioning Cards



### Team Work Commitments
* Weekly Meeting Times: _Thursdays, 5:45 onwards, in addition to extra time as needed._
* Your individual goal(s) for the project and your roles:    
    Ryan:  Coordinate team members as well as head coding in R. I will address project prompts and formalize the group's ideas and analyses.      
    Makenna:  My goal is to find insights about the growing food waste problem and identify areas for growth. My role will be to consolidate and analyze the data sets.    
    Jenny:  find data sets, coding in R, visualizing data with graphics.     
    Emran:   

* Weekly Communication: Facebook Messenger 
* Feedback/Communication Challenges, as well as communication challenges and work breakdown will also be communicated across the Facebook Messenger