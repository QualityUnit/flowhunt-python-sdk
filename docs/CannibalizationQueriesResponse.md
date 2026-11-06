# CannibalizationQueriesResponse

One page of cannibalized queries, and how many matched in total.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | [**WarehousePlatform**](WarehousePlatform.md) |  | 
**date_range** | [**CannibalizationDateRangeResponse**](CannibalizationDateRangeResponse.md) |  | 
**queries** | [**List[CannibalizationQuerySummaryResponse]**](CannibalizationQuerySummaryResponse.md) |  | [optional] 
**total_queries** | **int** |  | [optional] [default to 0]
**comparison_date_range** | [**CannibalizationDateRangeResponse**](CannibalizationDateRangeResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.cannibalization_queries_response import CannibalizationQueriesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CannibalizationQueriesResponse from a JSON string
cannibalization_queries_response_instance = CannibalizationQueriesResponse.from_json(json)
# print the JSON string representation of the object
print(CannibalizationQueriesResponse.to_json())

# convert the object into a dict
cannibalization_queries_response_dict = cannibalization_queries_response_instance.to_dict()
# create an instance of CannibalizationQueriesResponse from a dict
cannibalization_queries_response_from_dict = CannibalizationQueriesResponse.from_dict(cannibalization_queries_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


