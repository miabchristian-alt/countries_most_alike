# Countries Most Alike
ECON 3015A | Programming for Economics and Analytics
Cal Poly | Fall 2026
## Project Overview
**Research question:** How the different economic and social characteristics we use affect the grouping of countries. More specifically, I want to see how much removing GDP per capita changes the groups.

Since countries are grouped into developed, developing, and high and low income, it’s hard to determine the differences between countries. Two countries could be similar based on income but differ in so many other ways economically and socially. I wanted to see how the variables we use affect the grouping of countries.
## Data and Methodology
The data come from the World Happiness Report. The baseline contains 156 countries and six indicators:

- GDP per capita
- Social support
- Healthy life expectancy
- Freedom to make life choices
- Generosity
- Perceptions of corruption

Overall rank and Score aren't included because I wanted to group countries based on their characteristics rather than their overall happiness.

To group countries by similarity means to group countries with similar characteristics in one group. Instead of looking at countries by themselves, K-Means allows us to see patterns between countries based on multiple indicators that we might not have seen if we looked at countries individually. This is different than predicting an outcome because we are not trying to predict a specific outcome or value. We are using already existing data to find similarities and differences between countries.

A computational approach is helpful because comparing every country across many variables would be very difficult. K-Means uses distances between countries and group centers to make the groups.

## My Contribution
In my computational exploration, I used store data to learn how distance and standardization affect groups. The original classroom project uses 3 clusters. I used the classroom code for loading the data, standardizing it and making the groups. My contributions are interpreting the groups, comparing 3 and 4 clusters, checking standardization and removing GDP per capita.

I increased the number of clusters from 3 to 4 to see if adding a group would help see more similarities between countries. I kept the indicators, scaling and random seed the same and increased the number of clusters.

I also checked the importance of standardizing the indicators before using K-Means. I did this by comparing the standard deviations of each indicator before and after standardization. This is similar to what I did in milestone 2.

For my extension, I removed GDP per capita to see how much removing one economic variable would affect the grouping of countries. I kept the number of clusters at 3 so that I could see how removing GDP per capita affected the groups without changing the number of clusters.

## Results
### Original 3 Clusters

| Cluster | Number of Countries |
|---------|--------------------:|
| Cluster 0 | 82 |
| Cluster 1 | 46 |
| Cluster 2 | 28 |
| **Total** | **156** |

The original model groups the 156 countries into 3 clusters. Cluster 2 has the highest average values for all of the variables, with countries like Finland, Denmark, Norway, and Iceland. Cluster 1 has the lowest average GDP per capita, social support, and healthy life expectancy. Cluster 0 falls between cluster 1 and 2 but has the lowest average generosity.

One substantive difference between the groups is that cluster 0 has a higher average GDP per capita than cluster 1 but a lower average generosity. This shows how countries with stronger economic characteristics don't necessarily have higher values for every variable.

### Increasing to 4 Clusters

| Original Cluster | Countries in New Cluster 0 |
|------------------|---------------------------:|
| Cluster 0 | 15 |
| Cluster 1 | 7 |
| Cluster 2 | 5 |
| **Total** | **27** |

The four-cluster model identifies a group of 27 countries drawn from all three baseline groups, showing that adding a cluster can reorganize the groups rather than simply split one group.

### Checking Standardization

| Indicator | Standard Deviation Before | Standard Deviation After |
|-----------|--------------------------:|-------------------------:|
| GDP per capita | 0.397 | 1.0 |
| Perceptions of corruption | 0.094 | 1.0 |

Before standardization, GDP per capita had the largest standard deviation of 0.397, while perceptions of corruption had the smallest standard deviation of 0.094. This shows that GDP per capita had more variation in the values and could have a bigger influence on the distance calculations if the data wasn't standardized.

After standardization, all of the variables had a standard deviation of 1.0. This shows that the standardization was performed correctly and the indicators are on comparable scales.

Checking this is important because K-Means uses distance between observations to determine what groups each country belongs in. Without standardization, indicators with large variation could have a bigger influence on the results simply because of their scale. Standardizing the data helps prevent this from happening. This doesn't fully mean that every indicator has the same amount of influence on the groupings.

### Removing GDP per Capita

| Result | Number of Countries | Percentage |
|--------|--------------------:|-----------:|
| Changed groups | 8 | 5.13% |
| Remained in equivalent groups | 148 | 94.87% |
| **Total** | **156** | **100%** |

![Baseline membership compared with groups excluding GDP](results.png)

Removing GDP per capita changed the groups of 8 out of 156 countries (5.13%) after matching the cluster labels. The other 148 countries (94.87%) remained in equivalent groups. The adjusted Rand index was 0.842, which shows strong agreement between the two sets of groups.

The countries that changed groups were Tajikistan, Nepal, Cambodia, Iran, Georgia, Bangladesh, Iraq, and Rwanda. All 28 countries in the original cluster 2 remained together, and one additional country joined their group.

## Conclusions and Limitations
I expected removing GDP per capita to affect the groups, though the results show that most countries remained in similar groups even without GDP. This suggests that the other five indicators indicate many of the same similarities between countries. GDP still matters for some countries, but it is not the only characteristic that determines the groups. Other indicators, such as social support and healthy life expectancy, may be related to GDP, so removing GDP does not necessarily remove all information related to economic conditions.

Going back to my original research question, there is not necessarily one way to determine which countries are most alike. Although the computer determines the groupings using K-Means, the person conducting the analysis decides which indicators to include, how to scale them, and how many clusters to create. These decisions can influence the results and how we interpret economic and social similarities between countries.

The results can help identify countries with similar characteristics for further economic or policy investigation. They cannot show that GDP causes happiness or that one group is objectively better.

The analysis uses one dataset, six selected indicators, and a chosen number of clusters. Correlation between indicators can affect the groupings even after scaling. Future work could compare multiple years, investigate alternative numbers of clusters, or examine other economic indicators such as inequality.

## Project Resources
- [Jupyter Notebook](https://github.com/miabchristian-alt/countries_most_alike/blob/main/Final_Program_and_Analysis.ipynb)
- **Original Project:** Which Countries Are Most Alike, and Who Decides? — ECON 3015A classroom project and provided starter notebook.
- [Data](https://github.com/miabchristian-alt/countries_most_alike/blob/main/world_happiness_data.csv)

This project was completed as part of ECON 3015A
at California Polytechnic State University.
