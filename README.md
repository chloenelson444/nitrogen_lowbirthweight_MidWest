## Project Background
BioSand Health Institute is a mock public health non-profit located in and serving the U.S. Environmental Protection Agency (EPA) Region 7 ( Mid West- Kansas, Iowa, Missouri, and Nebraska).

The organization compiles regional health and environmental data, including behaviors, socioeconomic factors, and physical environment metrics (air quality, nitrogen levels in fertilizer). This project analyzes and synthesizes this data to 1) assess the health risks of nitrogen pollution on low birthweight and 2) develop a health risk assessment, guiding more effective program resource distribution and maximizing impact.

**Problem**: There is limited understanding of how nitrogen levels relate to key health outcomes such as low birthweight in the Midwest, creating challenges for planning and targeting intervention efforts.


**Goal**: To provide a nitrogen health risk assessment of county-level risk by analyzing spatial patterns between nitrogen concentrations and low birthweight outcomes

An interactive PowerBI dashboard can be viewed [here](https://app.powerbi.com/view?r=eyJrIjoiZDNkZmRiYmQtNDViOC00NDU2LTk1ZDAtMzc1N2FkZGFiNDBiIiwidCI6IjA2MTM4ZTY4LWJmOGItNDUwYS1iMmJmLWYyNTljMjczYWYxNiJ9).  


### Data Structure and Initial Checks

BioSand's finailized project database structure as seen below consists of three tables: geodata_county, county_nitrogen, and county_health. All can be joined using each county’s  Federal Information Processing Standard (FIPS) code. 
<br/>
<br/>


![](nitrogen_images/erd.png)


*county_health* table includes a total of 85 county-level health outcomes and indicators in the following areas: health behaviors (tobacco use, diet and exercise, alcohol and drug use), clinical care (access to care, quality of care), social and economic factors (education, employment, income), physical environment (air quality) and demographics (age, race/ethnicity). 

Further details on data sources, processing steps, and analyses are provided in the python code linked below:  
+ Data [sources, cleaning and preparation](source_and_carpentry.py) for analysis.   
+ Nitrogen: [Exploratory data analysis](ExploratoryDataAnalysis_Nitrogen.py) and [Geospatial autocorrelation](SpatialAutocorrelation_Nitrogen.py) (Hot spot analysis)  
+ Low Birthweight: [Exploratory data analysis](ExploratoryDataAnalysis_LB.py) and [Geospatial autocorrelation](SpatialAutocorrelation_LB.py) (Hot spot analysis)   
+ [Multiscale Geographical Weighted Regression](GWR_MGWR_LowBirthweight.py) (MGWR)
  
<br/>
<br/>


## Executive Summary 

### Overview of Findings 

The relationship between nitrogen levels and low birthweight (<2,500 g) rates varied across the Midwestern region (Kansas, Iowa, Missouri, and Nebraska) — with higher nitrogen rates in  northern Missouri, central Nebraska, and Kansas corresponding to increased rates of low birthweight. Recommendations include targeting efforts to reduce the impact of nitrogen runoff on birth outcomes in these  affected focus areas. 

Below is the summary section from the Power BI dashboard. More examples are included through the report. The entire interactive dashboard can be viewed [here](https://app.powerbi.com/view?r=eyJrIjoiZDNkZmRiYmQtNDViOC00NDU2LTk1ZDAtMzc1N2FkZGFiNDBiIiwidCI6IjA2MTM4ZTY4LWJmOGItNDUwYS1iMmJmLWYyNTljMjczYWYxNiJ9). 

![](nitrogen_images/summary.png)
  
<br/>
<br/>


## Insights Deep-Dive

### Nitrogen Landscape 

Nitrate levels in water resources have increased in many areas of the world largely due to applications of inorganic fertilizer and animal manure in agricultural areas. Nitrate ingestion from drinking water and nitrogen exposure has been associated with an increased risk of adverse birth outcomes such as low birthweight (Semprini, 2025; Temkin et al.,2019).  

This project examined the nitrogen landscape of EPA Region 7 (Midwest). Across the 1997–2017 period, the region averaged 77 kg of nitrogen applied per cropland acre. During these 20 years, Missouri consistently exhibited the highest nitrogen rate (M = 90.4 kg/acre), while Kansas had the lowest (M = 60.2 kg/acre).

![](nitrogen_images/state_nitrogenrate2.png)

Spatial analysis of 2017 data supported these trends, showing significant spatial autocorrelation (Moran’s *I* = 0.81; *p* = .001), with clusters of high nitrogen rates in southern Missouri and clusters of low rates in Kansas. Additional high-rate clusters were observed in northwest Nebraska, while lower-rate clusters appeared in southeastern Nebraska and the southwestern tip of Iowa.

In order to more clearly visually assess local spatial aggregation for nitrogen rates, a map was produced showing the distribution of significant (*p* < 0.05) LISAs across the four states - high clusters in **red**, low clusters in **blue**.

![](nitrogen_images/nitrogen_clusters.png)  


### Distribution of Low Birthweight Outcome

In the Midwest, the average rate of low birthweight (% of live births with low birthweight < 2,500 g) was 7.5%. Across the four states, Missouri exhibited the highest rate at 9.0%, while all other states averaged around 7.0%. Additionally, four of the five counties in the region with the highest percentages of low birthweight were located in Missouri. 

Spatial analysis of 2014-2018 aggregate data showed significant spatial autocorrelation (Moran’s I = 0.79; p = .001), with clusters of high low birthweight percentages in southern Missouri—mirroring nitrogen rate trends—and additional hot spots in southern Nebraska. Clusters of low percentages were observed in northern Kansas, eastern Nebraska, and northern Iowa.

![](nitrogen_images/lb_clusters.png)

### Nitrogen Health Risk Assessment

To examine the relationship between nitrogen and birth outcomes, a **Multiscale Geographically Weighted Regression (MGWR)** was conducted, with **low birthweight (<2,500 g)** as the target variable.

*(MGWR is a spatial regression approach that accounts for geographic variability, producing area-specific regression results and allowing for the creation of a localized nitrogen health risk landscape.)*

![](nitrogen_images/analytic_plan.png)

*Feature Selection* 

To better understand the relationship between nitrogen and low birthweight in the MGWR model, it was necessary to control for other factors that could influence low birthweight. [Correlation analyses](Correlation_LB.py), [forward selection process](FeatureSelection_LB.py), and [Ordinary Least Squares (OLS) regression](Regression_LB.py) were used to identify five additional independent variables from 85 county-level health indicators (see *county_health* table).   

  
<br/>
<br/>


![](nitrogen_images/correlations.png)

*Spatial Patterns*

All selected variables demonstrated significant spatial autocorrelation (p < 0.05). These five factors were included in the MGWR model alongside nitrogen rate as independent predictor variables. These variables included:

- Food insecurity (% of population lacking adequate access to food; correlation with low birthweight, *r* = 0.45)([GA](SpatialAutocorrelation_FoodInsecurity.py))
- Percent African American (*r* = 0.36)([GA](SpatialAutocorrelation_AfricanAmerican.py))
- Percent of adults reporting physical inactivity (*r* = 0.35)([GA](SpatialAutocorrelation_PhysicalInactivity.py))
- Rate of preventable hospital stays (*r* = 0.31)([GA](SpatialAutocorrelation_PreventableHospitalStay.py))
- Percent rural (*r* = −0.13)([GA](SpatialAutocorrelation_Rural.py))

 (<ins>GA</ins>) Geospatial autorrelation (Hot spot analysis) is provided in the python code linked next to each selected variable above.




*Spatial Model*

The final MGWR model explained **65% of the variance in low birthweight**, with nitrogen rate showing a **significant contribution**—indicating that nitrogen helps explain variability in low birthweight even when accounting for other relevant county health factors.

Nitrogen rate parameter estimates are displayed in the map below. These values show the **magnitude and direction** of the relationship between nitrogen rate and percent low birthweight.

- **Yellow, orange, and pink** indicate counties where a **significant positive relationship** exists—meaning that as nitrogen rate increases, low birthweight also increases.
- **Purple** indicates a **negative relationship**—as nitrogen rate increases, low birthweight decreases.

Results indicate considerable **spatial heterogeneity** in the nitrogen–low birthweight relationship across the region. In parts of Iowa and west Nebraska, as nitrogen rates increase, rates of low birth weight decrease. **Conversely, in Kansas, central Nebraska, and northern Missouri, higher nitrogen rates were associated with *increases* in low birthweight.**

![](nitrogen_images/nitrogen_parameteresitmate.png)

## Interpretation and Recommendations

These findings suggest that the impact of nitrogen varies by county, potentially reflecting local differences in agricultural practices, nitrogen runoff management, water safety infrastructure, and crop rotation patterns—all of which can influence how nitrogen enters and affects drinking water systems.

**Recommendations** include focusing intervention and monitoring efforts in counties showing a significant **positive relationship** between nitrogen rate and low birthweight—specifically **Kansas, central Nebraska, and northern Missouri.** These areas represent strong starting points for programs aimed at reducing nitrogen exposure and improving birth outcomes.

![](nitrogen_images/summary.png)

References:
Semprini, J. (2025). Public Water Quality and Birth Outcomes: Evidence from the World’s Largest Nitrate Removal Facility. medRxiv, 2025-05.  
Temkin, A., Evans, S., Manidis, T., Campbell, C., & Naidenko, O. V. (2019). Exposure-based assessment and economic valuation of adverse birth outcomes and cancer risk due to nitrate in United States drinking water. Environmental research, 176, 108442.
