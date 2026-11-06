# AiShareOfVoiceOverviewResponse

Serialize AI share of voice counts, changes, and daily values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**MetricAvailability**](MetricAvailability.md) |  | 
**current_percent** | **float** |  | [optional] 
**previous_percent** | **float** |  | [optional] 
**delta_percentage_points** | **float** |  | [optional] 
**current_numerator** | **int** |  | [optional] 
**current_denominator** | **int** |  | [optional] 
**previous_numerator** | **int** |  | [optional] 
**previous_denominator** | **int** |  | [optional] 
**series** | [**List[DailyValueResponse]**](DailyValueResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.ai_share_of_voice_overview_response import AiShareOfVoiceOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AiShareOfVoiceOverviewResponse from a JSON string
ai_share_of_voice_overview_response_instance = AiShareOfVoiceOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(AiShareOfVoiceOverviewResponse.to_json())

# convert the object into a dict
ai_share_of_voice_overview_response_dict = ai_share_of_voice_overview_response_instance.to_dict()
# create an instance of AiShareOfVoiceOverviewResponse from a dict
ai_share_of_voice_overview_response_from_dict = AiShareOfVoiceOverviewResponse.from_dict(ai_share_of_voice_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


