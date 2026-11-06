# MmmModelListResponse

Represent MmmModelListResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[MmmModelSummaryResponse]**](MmmModelSummaryResponse.md) |  | 
**count** | **int** |  | 

## Example

```python
from flowhunt.models.mmm_model_list_response import MmmModelListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmModelListResponse from a JSON string
mmm_model_list_response_instance = MmmModelListResponse.from_json(json)
# print the JSON string representation of the object
print(MmmModelListResponse.to_json())

# convert the object into a dict
mmm_model_list_response_dict = mmm_model_list_response_instance.to_dict()
# create an instance of MmmModelListResponse from a dict
mmm_model_list_response_from_dict = MmmModelListResponse.from_dict(mmm_model_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


