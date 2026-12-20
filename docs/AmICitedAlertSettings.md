# AmICitedAlertSettings

Per-domain performance and data-health alert thresholds.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  | [optional] [default to True]
**clicks_drop_percent** | **int** |  | [optional] [default to 20]
**min_previous_clicks** | **int** |  | [optional] [default to 200]
**clicks_drop_scopes** | **List[str]** |  | [optional] 
**revenue_drop_percent** | **int** |  | [optional] [default to 20]
**revenue_comparison** | **str** |  | [optional] [default to 'previous_period']
**revenue_same_weekday_weeks** | **int** |  | [optional] [default to 4]
**keyword_top10_enabled** | **bool** |  | [optional] [default to True]
**keyword_min_impressions** | **int** |  | [optional] [default to 100]
**keyword_tracked_only** | **bool** |  | [optional] [default to False]
**ai_clicks_drop_enabled** | **bool** |  | [optional] [default to True]
**min_previous_ai_clicks** | **int** |  | [optional] [default to 50]
**hourly_drop_enabled** | **bool** |  | [optional] [default to True]
**data_health_enabled** | **bool** |  | [optional] [default to True]
**channels** | [**AmICitedAlertChannels**](AmICitedAlertChannels.md) |  | [optional] 
**slack_integration_id** | **str** |  | [optional] 
**slack_channel_id** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_alert_settings import AmICitedAlertSettings

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAlertSettings from a JSON string
am_i_cited_alert_settings_instance = AmICitedAlertSettings.from_json(json)
# print the JSON string representation of the object
print(AmICitedAlertSettings.to_json())

# convert the object into a dict
am_i_cited_alert_settings_dict = am_i_cited_alert_settings_instance.to_dict()
# create an instance of AmICitedAlertSettings from a dict
am_i_cited_alert_settings_from_dict = AmICitedAlertSettings.from_dict(am_i_cited_alert_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


