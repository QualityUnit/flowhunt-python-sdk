# QueryDemandRequest

A bounded set of selected queries to look up demand for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**country** | **str** | ISO 3166-1 alpha-2 country code. | 
**language** | **str** | ISO 639-1 language code. | 
**network** | [**PlannerNetwork**](PlannerNetwork.md) |  | [optional] 
**refresh** | **bool** | Bypass the cached answer and ask Google again. | [optional] [default to False]
**queries** | **List[str]** |  | 

## Example

```python
from flowhunt.models.query_demand_request import QueryDemandRequest

# TODO update the JSON string below
json = "{}"
# create an instance of QueryDemandRequest from a JSON string
query_demand_request_instance = QueryDemandRequest.from_json(json)
# print the JSON string representation of the object
print(QueryDemandRequest.to_json())

# convert the object into a dict
query_demand_request_dict = query_demand_request_instance.to_dict()
# create an instance of QueryDemandRequest from a dict
query_demand_request_from_dict = QueryDemandRequest.from_dict(query_demand_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


