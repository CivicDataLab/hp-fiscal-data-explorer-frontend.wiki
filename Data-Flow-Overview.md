This page provides an overview of the key steps taken to translate the data response received from the API, into data visualizations.
This has been explained with regards to all the main data visualization verticals of the website.

1. When the App mounts first time, all the required API calls are made in order to fetch all 'visualization data' (from here on referred to as data) and all the related filters data (here on, referred to as 'filtersData'). These API calls are made using redux actions, and the response is transformed appropriately and stored in the corresponding reducers. The following are all the actions that are fired on App mount:

* `getExpSummaryData()`
* `getReceiptsData(initActiveFilters, initDateRange)`
* `getExpSchemesData(initData, initActiveFilters, initDateRange)`
* `getExpSchemesFiltersData(initAllFiltersData, initRawFilterDataAllHeads)`
* `getReceiptsDistrictwiseData(initData, initActiveFilters, initDateRange)`
* `getReceiptsDistrictwiseFiltersData(initAllFiltersData, initRawFilterDataAllHeads)`
* `getExpDistrictwiseData(initData, initActiveFilters, initDateRange)`
* `getExpDistrictwiseFiltersData(initData, initActiveFilters, initDateRange)`

Each of these actions & their corresponding reducer structures have been documented in detail in [the page: actions & reducers](https://github.com/CivicDataLab/hp-fiscal-data-explorer-frontend/wiki/Actions-&-Reducers)

## Overview of dataflow
Broadly speaking, these are the main steps that are involved **for each of the data visualization verticals** from the point the action is fired, till that data is finally fed to the data visualization component. Here you'll also find a brief overview of the flow of **'data transformation'** to **'updating visualization'** i.e. when filter or date range changes are applied:
1. Action fired when App mounts for the first time, in order to 'get data' and get the corresponding 'filters data (if any)'.
2. Data is 'transformed' and 'resturctured' so that it can be correctly fed to its corresponding data visualization component.
3. Received data is stored to the corresponding reducer.
4. The reducer's data is made available to the corresponding react 'master component' (you can think of it like a landing page) using `connect` & `mapStateToProps`. The master component houses 1-4 data visualization components, which, well, visualize the data.
5. The master component feeds this data that it receives to all the corresponding data visualization components AND the filter component as well.
6. In the master component, if filter OR date range is changed, action is fired to 'get data' again, taking into account the applied filters & date range.
7. In parallel, another action is fired to 'update filters data' ( because our filters are relational i.e. one afters the other.
8. Once again, 'new data' and 'new filters data' is pushed into their corresponding reducers, which are made available to their corresponding 'master components' which in turn feed and update the data visualization components & the filter component.

Now you probably want to go checkout [the page: actions & reducers](https://github.com/CivicDataLab/hp-fiscal-data-explorer-frontend/wiki/Actions-&-Reducers). It provides a detailed documentation of all that is written above, with specific focus on each of the data visualization verticals.