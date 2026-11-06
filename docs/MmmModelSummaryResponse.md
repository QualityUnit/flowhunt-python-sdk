# MmmModelSummaryResponse

Represent MmmModelSummaryResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**domain_id** | **str** |  | 
**purpose** | [**MmmPurpose**](MmmPurpose.md) |  | 
**experimental** | **bool** |  | 
**organic_channel_keys** | **List[str]** |  | 
**name** | **str** |  | 
**outcome** | **str** |  | 
**goal** | [**MmmConversionGoal**](MmmConversionGoal.md) |  | [optional] 
**currency** | **str** |  | 
**status** | **str** |  | 
**current_version_id** | **str** |  | 
**history_start** | **date** |  | [optional] 
**history_end** | **date** |  | [optional] 
**channel_count** | **int** |  | [optional] [default to 0]
**created_at** | **datetime** |  | 
**last_trained_at** | **datetime** |  | [optional] 
**updated_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.mmm_model_summary_response import MmmModelSummaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmModelSummaryResponse from a JSON string
mmm_model_summary_response_instance = MmmModelSummaryResponse.from_json(json)
# print the JSON string representation of the object
print(MmmModelSummaryResponse.to_json())

# convert the object into a dict
mmm_model_summary_response_dict = mmm_model_summary_response_instance.to_dict()
# create an instance of MmmModelSummaryResponse from a dict
mmm_model_summary_response_from_dict = MmmModelSummaryResponse.from_dict(mmm_model_summary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


