# MmmModelVersionListResponse

Represent MmmModelVersionListResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[MmmModelVersionResponse]**](MmmModelVersionResponse.md) |  | 
**count** | **int** |  | 

## Example

```python
from flowhunt.models.mmm_model_version_list_response import MmmModelVersionListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmModelVersionListResponse from a JSON string
mmm_model_version_list_response_instance = MmmModelVersionListResponse.from_json(json)
# print the JSON string representation of the object
print(MmmModelVersionListResponse.to_json())

# convert the object into a dict
mmm_model_version_list_response_dict = mmm_model_version_list_response_instance.to_dict()
# create an instance of MmmModelVersionListResponse from a dict
mmm_model_version_list_response_from_dict = MmmModelVersionListResponse.from_dict(mmm_model_version_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


