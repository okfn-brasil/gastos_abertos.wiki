# Endpoints (Version 1)

## Revenue

/api/v1/revenue/

 * years: []
 * page: Int
 * per_page_num: Int
 * codes: []
 * value_min: Float 
 * value_max: Float
 * desc: String
 * levels: Int
 * roots: []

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
