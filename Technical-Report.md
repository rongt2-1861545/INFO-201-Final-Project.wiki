**Interplay Between Food Importation/Exportation and Hunger Statistics Around the Planet**  
--- 
**Project: Hungry**  

Makenna Barton - bartonmj@uw.edu  
Jenny Rong - tianai.r.34289@gmail.com  
Ryan Huang - ryanh42@uw.edu  
Emran Nuru - emran13@uw.edu

Info-201: Technical Foundations of Informatics  
The Information School  
University of Washington  
Autumn 2019

## Introduction
#### Problem Situation
>Human malnutrition — defined as dietary energy consumption that falls under the minimum energy requirement defines as necessary[1] — and hunger are issues that are prevalent even today. By nature of this human problem, all humans are direct stakeholders in this issue: should food supply run short, people will starve. This also means that the whole of humanity is indirect stakeholders as well, with aligning values. Without proper nutrition and hunger, people cannot begin to focus on more intellectual pursuits that involve the advancement of society, instead of focusing their efforts on self-survival — akin to how society was able to progress in leaps and bounds once humans moved from hunter-gatherers to the technology of agriculture. As previously implied, hunger is an issue that can affect anyone. We believe that it should not be contentious to state that any individual person should have access to food (though that is not to say that this food should be free). 

>Obviously, much work has been done in the area of providing people with access to readily-available food (we define ‘access’ to food as physical proximity to foodstuffs, disregarding economic availability). As countries modernize and become more advanced, the issue of food production is trivialized. Supermarkets and food banks pop up, and the arduous process of farming and cultivating foodstuffs is then outsourced to companies and their farmers. Beyond this, we cannot claim we have a solution to world hunger. We certainly believe that access to food should be a fundamental human right — however, proposing such a solution is unrealistically ambitious and out of the scope of our project. What we can do, though, is analyze data on hunger and perhaps draw conclusions that may lend us insights and perspectives on how other, more cable entities may address this problem.

#### What is the problem?
>The issue is that there are still individuals today — even in developed countries — that do not have access to sufficient amounts of foodstuffs and as a result go hungry. This is not attributed to one single cause worldwide (or even country-wide), but rather a host of societal, economical, and discriminatory reasons. It is, again, out of our scope to pinpoint and detail all of these reasons, as well as to draw correspondences between countries that go hungry and specific reasons why.
#### Why does it matter?
>As previously mentioned, we believe that no human should go hungry due to a lack of access to food. All of humanity takes stock in ensuring this — individuals that need to focus on where their next meal is coming are less likely to confer a benefit toward the advancement of society, in an academic sense. Therefore, ensuring that individuals have proper access to foodstuffs may result in a greater total intellectual workforce working toward advancing humanity. Obviously, such advancement in society is generally considered to better quality of life.

#### How it will be addressed?
>We cannot claim to be capable of directly solving world hunger and malnutrition, as stated above in the problem situation. Our analyses, however, may reveal trends or patterns that may be more subtle. Using data from comprehensive and reliable datasets such as those from the Food and Agriculture Organization of the United Nations[2], we can create aggregate data: for example, we have created a world heatmap based on malnutrition statistics for each country. We plan on using various data visualizations — some of which interactive — that allows for easy comparison of data between countries and between time. Some examples beyond maps would be line plots across time or bar plots where each bar is a country. Such visualizations are intended to be decipherable by those who are not well-versed in data representations, since our audience is the general populace, including politicians and lawmakers.

## Research Questions
* What is the interplay between importation/exportation and hunger statistics? Is there a correlation between importation, exportation, and hunger?

* Which countries tend to have the highest rate of hunger and malnutrition? Is there anything in the data that indicates why this is the case? 


## Data Sets
*Import and export dataset:*  
http://www.fao.org/faostat/en/#data/TI
Created by the Food and Agriculture Organization of the United Nations (FAO), this trade database includes observations as countries with the following variables: year, export quantity, export value, import quantity and import value (all of the foodstuffs). The trade database includes all food and agricultural products imported/exported annually by all the countries in the world.

This dataset was accessed from the FAO website from the link above. It is approximately 650 observations. This dataset is great for a short span of time (the entries are from 2017), but will not be very indicative of the past.  

*Undernourished by country dataset:*  
https://ourworldindata.org/grapher/prevalence-of-undernourishment
This dataset measures the share of the population that has a caloric intake which is
insufficient to meet the minimum energy requirements necessary for a given individual. Countries with undernourishment under 2.5% are automatically given a value of 2.5%. This may be a weakness — hypothetically, a stellar country where no one is undernourished will still have a 2.5% undernourishment rate — small, but noticeable nonetheless.

*Global number of people who are undernourished:*   
https://ourworldindata.org/grapher/global-population-defined-as-undernourished?time=1991..2017
Gathered by ourworldindata, this dataset details the total number of people who are defined as undernourished in the world. An individual is considered to be undernourished when dietary energy consumption is less than a pre-determined threshold. This threshold is country-specific and is measured in terms of the number of kilocalories required to conduct sedentary or light activities. A weakness of this data is that the definition of how many kilocalories are required per person are needed per day may be off. For example, perhaps individuals burn more calories in the heat and temperature of a country was not considered in the data.


## Information Visualizations
With our research questions in consideration, we created four data visualizations:

*Visualization 1: World line chart of hunger over time.*  
We first want to begin setting the stage with why our project is useful and pertinent. Showing the statistics on just how many people still go hungry in the current day will bring a sense of perspective to those who are not necessarily exposed to hunger in their daily lives.

A line chart is the best representation for this because we are displaying one variable over time, and the slopes of lines connecting two years allow us to easily determine whether the trend is increasing or decreasing, and by how much.

*Visualization 2: World heatmap of hunger by countries.*  
We then want to elaborate further on our first graph, displaying hunger statistics of countries across the globe. We do this to move the user from a worldwide perspective to a country-by-country perspective. We can then also see that there is significant inequality in the percentages of people that go hungry per country. We can also begin to see regional patterns.

We chose a heatmap because it most easily allows users to discern the differences between countries with a color gradient. In addition, the things we are comparing, countries, are the key elements of a map and therefore fit.

*Visualization 3: World heatmap of exports by countries.*  
With the previous graph in mind, we want to see if there is any discernible relationship between exports and hunger. We hypothesize that there is at least some correlation, and thus we want to create a logical flow building to our final graph (which we plan to use to answer our final research question).

We chose a heatmap once again so that it is easy to compare to the second visualization, which is also a heatmap. As with before, this allows users to easily and quickly discern the differences between countries.

*Visualization 4:  Food Success Value per Country.*  
Following our first research question, we wanted to see if there was a way we could create a metric to overall determine success in a country in both the realms of low undernourishment rates and relatively high exports compared to imports. We assume that a relatively high export to import percentage means that a country is able to feed its general population while also exporting surplus. 

We then calculated a food success value (which is defined as percentage of total export over percent undernourishment) — see the Shiny app for more info — to then estimate the success of each country. 


## Technical Description of Shiny Application
> Our Shiny application consists of 4 pages, starting with our most broad data, narrowing to our final analysis. The first page introduces the topic and shows a graph of the global number of people that are undernourished. We then focus our analysis on the undernourishment rates by country as well as their exports on the next page. We end by creating a “food success” metric and compare that metric for each country, organized by region. All our data came from online data sources/banks and we loaded it in through csv files. For our analysis, we mainly used dplyr to wrangle the data paired with the ‘countrycode’ library to help combine our different datasets by country. We also used plotly, ggplot, and ggmap to create our visualizations. We organized our code into 3 files, an analysis.R file where we did all the data wrangling and visualization building, and ui.R, server.R files that controlled the function of our Shiny app. We made a separate data folder to hold all of our csv files. One of our visualizations takes in input from the ui and sends it to the server to produce new output, giving our users the ability to see the data over time. 

## Conclusion
Note: we are making the assumption that imports are necessary for nourishment. The food success value may break down in cases where goods not necessary for nourishment are imported at an abnormally high rate. For example: suppose Angola, a country with a low calculated food success value, has a culture in which luxury food items, such as truffles, are a key part of tradition. As a result, Angola would import a high amount of truffles — a food item that is definitely not necessary for nourishment. Without this expensive import, Angola’s percentage share of exports may be considerably higher and, in turn, it’s food success value may be higher. However, it is not feasible for us to catalogue exactly how many of each food product a country has imported, so our assumption that all imported food is necessary to survival will suffice. For the most part, we consider the data to be accurate upon considering a second assumption: countries will probably not start importing luxury food goods until they are wealthy enough, at which point undernourishment will already be low and the country will most likely be exporting many goods.

Strengths: 
Multiple datasets help ensure the accuracy of data.
Extensive datasets from credible sources allowed us to work with nuances in data.
Discussion and differing ideas allowed us to find the best 
Weaknesses:
Malnutrition and hunger are slightly different. We are conflating the two for simplicity, however.
As previously mentioned, we are making the assumption that food imports are necessary for nourishment.
Lessons learned:
We found groupwork to be most effective when everyone was working together in person.
Setting concrete goals for individuals (such as assigning one data visualization to each person) was the easiest way to get work done.
Future work: 
Countries are huge, and different regions within each country may differ in hunger rates. Different regions could be instead analyzed.
Hunger and malnutrition could be separated into two distinct definitions, and then the data could be analyzed and compared to see the differences between hunger and malnutrition.
There could be extensive work done into the type of food product imported/exported. For example, luxury goods/hunger rates could be studied.


Answers to our Research Questions:
* The regions in which undernourishment and hunger rates are high are generally correlated to regions that have low importation/ exportation (food). For example, the continent of Africa shows very high rates of undernourishment but low importation/ exportation and the continent of North America shows really low rates of undernourishment and high rates of importation/ exportation. However, it is important to note correlation does not imply causation and that hunger may be caused by other factors such as war or famine.

* Some of the countries that have the highest rates of hunger and malnutrition are Afghanistan (30.3%), Yemen (34.4%)  and most countries in Africa- countries such as Zimbabwe (46.6%), Central African Republic (61.8%), and Madagascar (43.1%). These countries have high rates of malnutrition and hunger, possibly indicated by low rates of importation / exportation of food. From the graph above, it is evident that these variables generally correlate.


## References 
[1] https://ourworldindata.org  
[2] http://www.fao.org/faostat/en/#data/FBS  
[3] https://www.usda.gov/foodwaste/faqs  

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
* Makenna: Overall, I enjoyed this project. I found it both challenging and rewarding. This project brought an important world issue into perspective for me. The data that we found and the visualizations that we made helped me to see how many countries have undernourishment problems. I think more people need to be educated on this topic and I am thankful this project allowed me to investigate the issue a little further.
The main challenge for me in this project was working with all the new libraries and servers. This class was my first time working collaboratively on GitHub and I faced merge conflicts a few times that I found were challenging to solve. This was also my first time using Shiny in R. I had to look through the documentation many times to try to find ways to accomplish what I wanted. More specifically, creating a navigable page, effective widgets and formatting text were most challenging for me. Additionally, I found the group work in this project very challenging. It was hard to share code between groupmates and it seemed we all had a different vision for each part of the project that we had to settle on. These were issues I was stuck on, but now I feel I could effectively find information online to guide my coding in R. I also feel very comfortable with GitHub and the pushing and pulling process. Most importantly, I learned the data wrangling power of R and will definitely use it in the future for data analysis. Moving forward to future projects, I will make sure to define group roles much more clearly so we are all doing equal work.

* Ryan: This project was definitely an exercise in reading online documentation and learning where to look for the answers to my problems. In working on this project, I learned to more critically think about why I was coding things in a certain way — and in doing so, our project went through many iterations. For example, on the final graph, we changed up our x axis variable many times until finally creating and arriving at the “food success” metric. We decided on this variable after putting in much thought on what purpose the graph served. Food success allowed us to encode an interplay of two variables into one: import/export values, and undernourishment percentages.
In the future, I would definitely try to add more functionality to the graphs (for example, clicking on a country would make a label pop up and remain there for easy comparison. I would also outline what each group member has to do/make deadlines for ourselves so that we stay on track.
For me, minor frustrations arose in working with code that I did not write. Albeit simple code, much of which was very similar to code in previous assignments and examples in lecture, I still found that it took a bit of time to fully grasp the intricacies of my partners’ work. What pushed me to keep working (aside from not letting my group down, of course) was the little bells and whistles I found that I could add to graphs. Most of them did not come to fruition — for example, permanence on interactive graph labels or various sorting/classification widgets — but I am satisfied with the knowledge I gained in attempting to do so and the resultant from the knowledge I gained.

* Jenny: I think this project has helped me understood more about r programming, data visualization, and it was interesting to learn and explore the shiny app. I think the shiny app is a really helpful tool to build an interactive report and have the users to better understanding the data and interact with the dataset themselves. I also enjoyed working with the group and discussing with each other to figure out our approaches. Our topic of discovering the relationship between the Importing and Exporting Food on Hunger Rates Globally is also worth to explore and we learned a lot about the global situation of hunger. One thing I found was challenging for our group is that it was difficult to represent the food success of each country by just looking at the world maps. Then our group members came up with the idea of using a mathematical function to quantify the level for the food success for each country. For future work of data analyzing, I think one of the most important things is to have a comprehensive and reliable source for the datasets, and this would be really helpful in the future analyzing work. for this project, the best dataset we found is still missing the data for some of the years, which has caused a little confusion when we were building up the models. I’m looking forward to performing more exciting data analysis projects in the data science field in the future and I will keep practicing my programming skills along the way.

* Emran: I found this project very interesting because before I was not aware of world hunger. But after completing this project, I realize that I actually learned a lot about this prominent issue that is affecting our world. Malnutrition to a lot of us is not something we think about in the daily because of where we are and our privileges. So, I think this is something everyone should consider doing in some sort of way, just to be informed of our world. However, the process was frustrating when my codes didn’t work. For example, while working on the first visual I found all the data I needed but I couldn’t make the line graph interactive. I tried everything that I could think of and I still wasn’t getting any progress.  My teammates then got involved and offered ideas and as a team, we were eventually able to figure it out and make the graph interactive. The other frustrating thing was sometimes we were not able to get the exact data we wanted because some of the countries don’t have a record of their malnutrition data. For example, we could not find the exportation/ importation data for food for Ethiopia in 2017. In the future, I would develop the maps interactive system to provide the user with a lot more information about the countries. Such as, data about farmers, drought, war and many other reasons that might be a cause of this leading world issue- malnutrition. This project helped me as a thinker because it pushed me to study global malnutrition. Not only that, as I was doing research for the project I gained more knowledge about a lot of countries’ needs and reasons for the hunger issues. Also, I felt like I became a better coder because I had to do a lot of trial and error to fix issues in the codes. Overall the project has helped me become a more knowledgeable person.


## Appendix 3: Use of Envisioning Cards
> Throughout the course of our project, we have used envisioning cards to consider our path of work. For example, the temporally related cards like the long now card or the obsolescence made us think about the time period our cards were dealing with, and how time between different datasets might conflict. 
The envisioning cards also helped us in our analyses: the “accounting for culture” card got us thinking: what if a country has a culture where luxury food goods — truffles, for example — are imported for ceremonies/traditions? These foods cannot nourish people, but they certainly are expensive. This was a possible (but not very likely) skew that may occur in our data. 

We also considered who made our datasets, who was going to use our data, and if the data gathered is excluding anybody who chose not to participate in whatever surveying methods used. Unfortunately, some of these questions could not be answered, but the cards still granted valuable insights into nuances that we would not have considered otherwise. 



### Team Work Commitments
* Weekly Meeting Times: _Thursdays, 5:45 onwards, in addition to extra time as needed._
* Your individual goal(s) for the project and your roles:    
    Ryan:  Coordinate team members as well as head coding in R. I will address project prompts and formalize the group's ideas and analyses.      
    Makenna:  My goal is to find insights about the growing food waste problem and identify areas for growth. My role will be to consolidate and analyze the data sets.    
    Jenny:  find data sets, coding in R, visualizing data with graphics.     
    Emran:   

* Weekly Communication: Facebook Messenger 
* Feedback/Communication Challenges, as well as communication challenges and work breakdown will also be communicated across the Facebook Messenger