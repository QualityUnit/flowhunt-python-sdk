# MmmReadinessResponse

Represent MmmReadinessResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 
**checked_at** | **datetime** |  | 
**dataset_fingerprint** | **str** |  | 
**weeks** | **int** |  | 
**issues** | [**List[MmmReadinessIssueResponse]**](MmmReadinessIssueResponse.md) |  | 

## Example

```python
from flowhunt.models.mmm_readiness_response import MmmReadinessResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmReadinessResponse from a JSON string
mmm_readiness_response_instance = MmmReadinessResponse.from_json(json)
# print the JSON string representation of the object
print(MmmReadinessResponse.to_json())

# convert the object into a dict
mmm_readiness_response_dict = mmm_readiness_response_instance.to_dict()
# create an instance of MmmReadinessResponse from a dict
mmm_readiness_response_from_dict = MmmReadinessResponse.from_dict(mmm_readiness_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


