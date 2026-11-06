# MmmJobProgress

Latest observed phase of a running or completed training job.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**phase** | [**MmmTrainingPhase**](MmmTrainingPhase.md) |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.mmm_job_progress import MmmJobProgress

# TODO update the JSON string below
json = "{}"
# create an instance of MmmJobProgress from a JSON string
mmm_job_progress_instance = MmmJobProgress.from_json(json)
# print the JSON string representation of the object
print(MmmJobProgress.to_json())

# convert the object into a dict
mmm_job_progress_dict = mmm_job_progress_instance.to_dict()
# create an instance of MmmJobProgress from a dict
mmm_job_progress_from_dict = MmmJobProgress.from_dict(mmm_job_progress_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


