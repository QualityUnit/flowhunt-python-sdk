# QueryDemandResult

Planner demand for a bounded set of selected queries.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provenance** | [**PlannerProvenance**](PlannerProvenance.md) |  | 
**items** | [**List[QueryDemandRow]**](QueryDemandRow.md) |  | 

## Example

```python
from flowhunt.models.query_demand_result import QueryDemandResult

# TODO update the JSON string below
json = "{}"
# create an instance of QueryDemandResult from a JSON string
query_demand_result_instance = QueryDemandResult.from_json(json)
# print the JSON string representation of the object
print(QueryDemandResult.to_json())

# convert the object into a dict
query_demand_result_dict = query_demand_result_instance.to_dict()
# create an instance of QueryDemandResult from a dict
query_demand_result_from_dict = QueryDemandResult.from_dict(query_demand_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


