# Endpoints (Version 1)

## Revenue

### List revenues 

/api/v1/receita/list
 * **years: [year_min (Int), year_max (Int)]**

   If passed just one year, return data just for this year. 

 * **page: (Int)**
 * **per_page_num: (Int)**

*ARGUMENTS NOT IMPLEMENTED YET*:

 * codes: []
 * value_min: Float 
 * value_max: Float
 * desc: String

### Revenues totalization by level

/api/v1/receita/total

 * **code: (String: 1.1.1)**
 * **years: (Int)**
 * **drilldown: (Boolean: true or false, default is false)**

?code=1.1.1&years=2013

### Revenues grouped by level

/api/v1/receita/grouped

 * **level: (Int)**
  
  The level must be a number between 0 and 5.

 * **years: [year_min (Int), year_max (Int)]**

   If passed just one year, return data just for this year.

### Revenues codes descriptions

/api/v1/receita/code

 * **code: [revenue code (String)]**

  Code to get revenue description.

### Revenues Time Series information

/api/v1/receita/series

 * **code: [revenue code (String)]**

  List of codes to get revenue time series information.

## Planning

/api/v1/planning

 * subprefs: []
 * districts: []
 * page: Int
 * per_page_num: Int
 * functions: []
 * subfunctions: []
 * description: String
 * value_min: Float
 * value_max: Float
 * group_by: ['function', 'subfunction']

## Execution

/api/v1/execution

Same arguments of planning

## Sub prefectures

/api/v1/subprefs

 * districts: Boolean

## Districts

/api/v1/districts

 * subprefs: Boolean

## Functions 

/api/v1/functions

 * subfunctions: Boolean

## Subfunctions

/api/v1/subfunctions

 * Functions: Boolean
