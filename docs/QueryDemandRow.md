# QueryDemandRow

Planner demand matched onto one requested query.  ``matched_keyword`` is the keyword Google returned the metrics under, which can be a close variant of the query. Queries that resolve to the same returned keyword share one ``variant_group`` and one demand figure, which must never be summed across them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **str** |  | 
**matched_keyword** | **str** |  | [optional] 
**variant_group** | **str** |  | [optional] 
**variant_group_size** | **int** |  | [optional] [default to 0]
**metrics** | [**PlannerKeywordMetrics**](PlannerKeywordMetrics.md) |  | [optional] 
**demand_status** | [**DemandStatus**](DemandStatus.md) |  | 

## Example

```python
from flowhunt.models.query_demand_row import QueryDemandRow

# TODO update the JSON string below
json = "{}"
# create an instance of QueryDemandRow from a JSON string
query_demand_row_instance = QueryDemandRow.from_json(json)
# print the JSON string representation of the object
print(QueryDemandRow.to_json())

# convert the object into a dict
query_demand_row_dict = query_demand_row_instance.to_dict()
# create an instance of QueryDemandRow from a dict
query_demand_row_from_dict = QueryDemandRow.from_dict(query_demand_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


