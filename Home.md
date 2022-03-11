
![](./assets/viewNetwork.PNG)

Spatial Inequality and the Smart City (SISC) decision support tool supports users to consider the gains and losses of positioning air quality sensors in different locations across a Local Authority.

## What is Spatial Inequality and the Smart City?
SISC is a Turing Institute project exploring how decision makers choose where to place sensors across cities in a way that serves different communities in a 'fair' manner. Given that population density and characteristics vary across the city, along with our patterns of movement, placing sensors has the potential to increase, as well as address, inequalities. The project takes air quality sensors as a focus to consider how decisions makers currently determine sensor distribution and how a decision support tool might assist them. 

## What does the decision support tool do?
The tool collects small-area (output area) demographic data and presents each feature as a layer to overlay onto a base map. This features aims to provide decision makers with selected data at their fingertips, most adjusted to represent density (% per km2) to aid comparison. 

The decision maker can generate possible optimum sensor networks by selecting criteria:
 * their priority groups (residents, workers, under 16s or over 65s), referred to as 'objectives'
 * number of sensors
 * theta (distance over which you consider citizen coverage to decay)
 
 200 possible sensor networks are plotted on a scatter graph. Each network appears once for each of the objectives, plotted against 'coverage', the degree to which the network provides coverage for the people described by that objective (on a scale from 0 to 1). The user can select a network and view where it appears in the columns for the other objectives. In this way the user can see how a network might perform very well for objective 1, but less well for objective 2. The networks can also be filtered by selecting a minimum acceptable coverage for a priority objective. For example, if residents having a coverage value of 0.5 is the minimum acceptable, all networks meeting this criteria will be highlighted across the other objectives. 
 
 Once the user has chosen a network, the tool can plot the sensors on the base map, overlayed on any selected data layers. The overall coverage of output areas across the Local Authority is illustrated. 
 
 ## What is theta?
 An air quality sensor has a distance over which it can measure air quality within. However, for the purposes of this project, we are considering an alternative definition for distance covered, 'theta'. This is used to describe the area around a sensor we could consider citizens within that area to be satisfied by a sensor. The user can adjust this value to 100m, 250m and 500m. This effects the placement of sensors and the coverage value of each network. 
 
 ## Why were output areas chosen as the smallest level of granularity?
[Output areas](https://www.ons.gov.uk/methodology/geography/ukgeographies/censusgeography#output-area-oa) are the smallest areas that a range of census statistics are widely available for. They are made up of adjacent postcode areas of approximately equal population numbers. Areas are grouped with an attempt to place areas with similar tenure and dwelling types together. Similarly, urban and rural areas were grouped where possible. 
                              
 ## Where can sensors be positioned within an output area?
 For the purposes of this optimisation one sensor is placed per output area at the population weighted centroid. As output areas are the most granular level of data we are using, we do not know where in each output area the residents and workers are based. Therefore, we assume them to be at the population centroid.  todo  source reference?
 
 ## How is the coverage for an output area calculated? Why does an output area have a coverage value despite not having a sensor?
If an Output Area has a sensor, the population is considered completely covered. Neighbouring Output Areas are covered to a lesser degree, calculated using theta. The coverage for individual 
objectives is calculated using the same principle. 

## How are the sensor networks generated?

Sensor networks are generated using a genetic algorithm which attempts tot identify networks that best cover the objectives. 
