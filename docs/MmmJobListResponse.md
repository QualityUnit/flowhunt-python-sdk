# MmmJobListResponse

Represent MmmJobListResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[MmmJobResponse]**](MmmJobResponse.md) |  | 
**count** | **int** |  | 

## Example

```python
from flowhunt.models.mmm_job_list_response import MmmJobListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmJobListResponse from a JSON string
mmm_job_list_response_instance = MmmJobListResponse.from_json(json)
# print the JSON string representation of the object
print(MmmJobListResponse.to_json())

# convert the object into a dict
mmm_job_list_response_dict = mmm_job_list_response_instance.to_dict()
# create an instance of MmmJobListResponse from a dict
mmm_job_list_response_from_dict = MmmJobListResponse.from_dict(mmm_job_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


