# MmmJobResponse

Represent MmmJobResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**model_id** | **str** |  | 
**kind** | **str** |  | 
**status** | **str** |  | 
**model_version_id** | **str** |  | 
**created_at** | **datetime** |  | 
**started_at** | **datetime** |  | 
**finished_at** | **datetime** |  | 
**error_code** | **str** |  | 
**error_message** | **str** |  | 
**progress** | [**MmmJobProgress**](MmmJobProgress.md) |  | [optional] 

## Example

```python
from flowhunt.models.mmm_job_response import MmmJobResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmJobResponse from a JSON string
mmm_job_response_instance = MmmJobResponse.from_json(json)
# print the JSON string representation of the object
print(MmmJobResponse.to_json())

# convert the object into a dict
mmm_job_response_dict = mmm_job_response_instance.to_dict()
# create an instance of MmmJobResponse from a dict
mmm_job_response_from_dict = MmmJobResponse.from_dict(mmm_job_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


