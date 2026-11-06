# CannibalizationQueryResponse

One query with competing URLs and leader changes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **str** |  | 
**total_impressions** | **int** |  | 
**flipped** | **bool** |  | 
**flip_count** | **int** |  | 
**urls** | [**List[CannibalizationUrlResponse]**](CannibalizationUrlResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.cannibalization_query_response import CannibalizationQueryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CannibalizationQueryResponse from a JSON string
cannibalization_query_response_instance = CannibalizationQueryResponse.from_json(json)
# print the JSON string representation of the object
print(CannibalizationQueryResponse.to_json())

# convert the object into a dict
cannibalization_query_response_dict = cannibalization_query_response_instance.to_dict()
# create an instance of CannibalizationQueryResponse from a dict
cannibalization_query_response_from_dict = CannibalizationQueryResponse.from_dict(cannibalization_query_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


