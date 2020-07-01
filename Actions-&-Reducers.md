**Detailed documentation of actions & reducers for each of the data-visualization verticals**

## Expense Details : Districtwise

### Action


**Function**
`getExpDistrictwiseData( initData, activeFilters, dateRange, triggeredByDateRangeChange = false)`

**Arguments**

| Name | Type  | Structure | Description |
| - | - | - | - |
| initData | Object |  |
| activeFilters | Object | `{ key : [ value1, value2 ... ], ... }` |
| dateRange | Array | `[ dateFrom : YYYY-MM-DD, dateTo : YYYY-MM-DD ]` |
| triggeredByDateRangeChange | Boolean |  | this is optional and has a default value of false. This is only passed as 'true' when the actiom is being fired by a dateRangeChange handler |




