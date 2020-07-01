**Detailed documentation of actions & reducers for each of the data-visualization verticals**

## Expense Details : Districtwise



### Action



**Function**
`getExpDistrictwiseData( initData, activeFilters, dateRange, triggeredByDateRangeChange = false)`



**Arguments**

| Name                       | Type    | Structure                                        | Description                                                  |
| -------------------------- | ------- | ------------------------------------------------ | ------------------------------------------------------------ |
| initData                   | Object  |                                                  |                                                              |
| activeFilters              | Object  | `{ key : [ value1, value2 ... ], ... }`          |                                                              |
| dateRange                  | Array   | `[ dateFrom : YYYY-MM-DD, dateTo : YYYY-MM-DD ]` |                                                              |
| triggeredByDateRangeChange | Boolean |                                                  | this is optional and has a default value of false. This is only passed as 'true' when the actiom is being fired by a dateRangeChange handler |



**Description**



***

*Section 1*

***

Whenever this action is fired, (which could be because of 1 of 3 reasons:

- On first time app load
- On filterChange
- On dateRangeChange



The first thing it does is, tries to avoid making the api call and retrieving the data from the redux store itself. It can do this only if ALL 3 conditions are met (AND):

- 'initData' already exists in the store. (initData is saved in the redux store, the first time the action is fired on App mount)
- 0 filters are being passed in the activeFilters array. (this could happen if the user has deselected all filters)
- the action has NOT been triggered by dataRangeChange.



If these conditions are met, the api call is avoided and the data is set in the redux store by dispatching **HYDRATE_EXP_DISRTRICTWISE_DATA_FROM_INIT_DATA**

```javascript
dispatch({
  type: HYDRATE_EXP_DISTRICTWISE_DATA_FROM_INITDATA,
  payload: {
    data: initData,
    dateRange: dateRange,
    activeFilters: activeFilters
  }
});
```





***

*Section 2*

***



**ELSE**

we need to prep the payload for the api call. First we run some functions:

### 

`1. calcMonthOrWeek(dateFrom, dateTo)`

| Name     | Type   | Structure    | Description                                                  |
| -------- | ------ | ------------ | ------------------------------------------------------------ |
| dateFrom | String | `YYYY-MM-DD` | Destructured from the dateRange value passed into the action |
| dateTo   | String | `YYYY-MM-DD` | Destructured from the dateRange value passed into the action |

**RETURNS:** either **'week'** or **'month'**





`2. createObjForPayload(activeFilterVals, activeFilterKeys)`

| Name             | Type  | Structure | Description                                                  |
| ---------------- | ----- | --------- | ------------------------------------------------------------ |
| activeFilterKeys | Array |           | extracted from activeFilters object using `Object.keys(...)` |
| activeFilterVals | Array |           | extracted from activeFilters object using `Object.values(...)` |

createObjForPayload function restructures the activeFilters data that the react component provides to this action, into a format that is required by the API.

**the following is the activeFilters data transformation flow:**



1. **Initial Data:** activeFilters

```javascript
{
  District: [ "BILASPUR" ],
  Treasury_Code-Treasury: [ "BLP01-NAINA DEVI/SWARGHAT", "BLP02-GHUMARWIN" ]
}

```



2. **Arguments Data:** 

activeFilterKeys

```javascript
["District", "Treasury_Code-Treasury"]
```



activeFilterVals

```javascript
[
	["BILASPUR"],
	[ "BLP01-NAINA DEVI/SWARGHAT", "BLP02-GHUMARWIN" ]
]
```



3. **Final Object For Payload**

```javascript
{
	District: "\"BILASPUR\"",
  Treasury: "\"NAINA DEVI/SWARGHAT\",\"GHUMARWIN\"",
  Treasury_Code: "\"BLP01\",\"BLP02\""
}
```







***

*Section 3*

***



Axios API call is now made to fetch the required data:

**API String**

[**https://hpback.openbudgetsindia.org/api/treasury_exp**](https://hpback.openbudgetsindia.org/api/treasury_exp)



**Query Parameters**

| Param | Value      | Type   | Structure  | Description                     |
| ----- | ---------- | ------ | ---------- | ------------------------------- |
| start | dateFrom   | String | YYYY-MM-DD |                                 |
| end   | dateTo     | String | YYYY-MM-DD |                                 |
| range | month_week | String |            | can be either 'month' or 'week' |



**body**

`{ filters: objForPayload }`



**config:**

`{ headers: { "content-type" : "application/json" } }`





Finally, this is the structure of the response data. Two structures are possible

- response when range=week
- response when range=month

The two are slightly different from each other

```javascript
//range = week
{
  count: n,
  records: {
    <district_name> : [
      [ <week_no>, [ <gross>, <AGDED>, <BTDED>, <netPayment>] ],
      ...
    ],
    ...
  }
}
```



```javascript
//range = month
{
	count: n
	records: {
    <district_name> : [
      [ <gross>, <AGDED>, <BTDED>, <netPayment>],
      ...
    ],
    ...
  }
}
```





***

*Section 4*

***



Now we need to restructure the response data so that it fits the 'structure requirement' of each of the data visualization components that this data is going to feed. So a few more calculations:



` 1. calcXTickFormats( month_week, districtwiseExpVals, dateTo, dateFrom )`

| Name                | Type   | Structure    | Description                                                  |
| ------------------- | ------ | ------------ | ------------------------------------------------------------ |
| month_week          | String |              | Can be either 'month' or 'week'                              |
| districtwiseExpVals | Array  |              | Extracted from api response `res.data.records` using the `Object.values(...)` function |
| dateTo              | String | `YYYY-MM-DD` | Destructured from the dateRange value passed into the action |
| dateFrom            | String | `YYYY-MM-DD` | Destructured from the dateRange value passed into the action |

This function returns a bunch of corresponding strings to the week received from res.data. 

These strings are used as ticks against the x-axis, **for the weekwise data display.**

The string returned is of the format: `DD-MMM - DD-MMM YY`

if the year has switched at a particular tick then the format is: `DD-MMM YY - DD-MMM YY`





NOW WE START STRUCTURING ALL THE RESPONSE DATA INTO A 'SHAPE' THAT SUITS EACH OF OUR DATAVIZ COMPONENTS, I.E :

- **BarChart**
- **LineChart**
- **Map**
- **Table**



we map through the `<districts_name>`s,

and for each district, we map through the parent array containing the 'value arrays' ( `[<gross>, <AGDED>, <BTDED>, <netPayment> ]` ) & from that we extract all the data and reshape it as follows:



```javascript
//tempLineChartData	

tempLineChartData = [
 {
   districtName: <district_name>,
   datewiseExp: [
   {
   	idx: <Number>,
    districtName: <String>,
    date: <String>,
    gross: <Number>,
    AGDED: <Number>,
    BTDED: <Number>,
    netPayment: <Number>,
   },
   ...
	],
  totalExp: {
  	districtName: <String>,
    gross: <Number>,
	  AGDED: <Number>,
	  BTDED: <Number>,
    netPayment: <Number>
  }
 },
 ...
]
```



```javascript
//tempBarChartData

tempBarChartData = [
 {
   districtName: <String>,
   gross: <Number>,
	 AGDED: <Number>,
	 BTDED: <Number>,
   netPayment: <Number>
 },
 ...
]

```



**mapData** is a slightly unique case, because we inject our data into a pre-existing geojson of HP districts. So I'll skip the details of this geojson structure and only illustrate the part that is relevant to us:

```javascript
//tempMapData

{

 type: <some_type>,
 features: [
  {
  	type: <some_type>,
   	properties: {
    	...,
    	districtName: <String>, 
    	gross: <Number>,
    	AGDED: <Number>,
    	BTDED: <Number>,
    	netPayment: <Number>,
    	...
   	}
  },
  ...
 ]
}
```

*NOTE: the 'districtName' pre-exists in the GEO-JSON itself. we do not populate it. But we use it as an identified in order to populate our expense numbers in the correct object.*



**tableData: ** the way our table component takes in data is that it requires two arrays:

```javascript
headers : [
 { key: 'some_property_name_1', header: 'name_to_display_in_header_1' },
 { key: 'some_property_name_2', header: 'name_to_display_in_header_2' },
 ...
]
```

```javascript
rows : [
 {
 		some_property_name_1: <String>,
  	some_property_name_2: <String>
 },
 ...
]
```



basically the keys defined in the header become the property names for each row object.



**Example Row:**

```javascript
{
  id: 0
  districtName: "BILASPUR"
  treasuryCode: "all - all - all"
  budgetCode: "all - all - all - all - all - all - all - all - all"
  gross: "16099.78"
  AGDED: "2550.03"
  BTDED: "617.12"
  netPayment: "12932.62",
}
```

*the treasury code is a string denoting the current active treasury filters.* 

*the budget code is a string denoting the current active treasury filters.*





***

*Section 5*

***

Finally all this data is pushed into the reducer using `GET_EXP_DISTRICTWISE_DATA`  in the following format. 

After this. our component gets access to the data and is ready to render the data visualizations

```javascript
dispatch({
  type: GET_EXP_DISTRICTWISE_DATA,
  payload: {
    data: {
      mapData: tempMapData,
      barChrtData: {
        data:tempBarChrtData
      },
      lineChrtData: {
        xLabelVals: month_week === "week" ? 'null' : 'null',
        xLabelFormat: month_week === "week" ? xTickFormats : tempLineChrtData[0].datewiseExp.map(d => d.date),
        data:tempLineChrtData
      },
      tableData: tempTableData
    },
    dateRange: dateRange,
    activeFilters: activeFilters
  }
});
```

