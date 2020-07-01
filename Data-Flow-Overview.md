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

Each of these actions & their corresponding reducer structures have been documented in detail in 