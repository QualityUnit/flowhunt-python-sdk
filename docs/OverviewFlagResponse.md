# OverviewFlagResponse

Serialize one stable, actionable attention signal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | 
**severity** | [**FlagSeverity**](FlagSeverity.md) |  | 
**title** | **str** |  | 
**detail** | **str** |  | [optional] 
**destination** | [**OverviewDestinationResponse**](OverviewDestinationResponse.md) |  | 
**current_clicks** | **int** |  | [optional] 
**previous_clicks** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.overview_flag_response import OverviewFlagResponse

# TODO update the JSON string below
json = "{}"
# create an instance of OverviewFlagResponse from a JSON string
overview_flag_response_instance = OverviewFlagResponse.from_json(json)
# print the JSON string representation of the object
print(OverviewFlagResponse.to_json())

# convert the object into a dict
overview_flag_response_dict = overview_flag_response_instance.to_dict()
# create an instance of OverviewFlagResponse from a dict
overview_flag_response_from_dict = OverviewFlagResponse.from_dict(overview_flag_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


