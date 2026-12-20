# AmICitedGA4SettingsResponse

Resolved retention and attribution settings plus stored-data details.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**retention_days** | **int** |  | 
**default_retention_days** | **int** |  | [optional] [default to 396]
**attribution_lookback_days** | **int** |  | 
**conversion_count_tolerance** | **int** |  | 
**revenue_tolerance_micros** | **int** |  | 
**ad_cost_tolerance_micros** | **int** |  | 
**direct_unattributed_share_move_threshold** | **float** |  | 
**default_conversion_count_tolerance** | **int** |  | [optional] [default to 0]
**default_revenue_tolerance_micros** | **int** |  | [optional] [default to 1]
**default_ad_cost_tolerance_micros** | **int** |  | [optional] [default to 1]
**default_direct_unattributed_share_move_threshold** | **float** |  | [optional] [default to 0.15]
**default_attribution_lookback_days** | **int** |  | [optional] [default to 90]
**stored_row_count** | **int** | Null when the warehouse cannot measure it | [optional] 
**estimated_logical_bytes** | **int** | Tenant row count times each table&#39;s average logical row size | [optional] 
**retained_fields** | **List[str]** |  | 
**personal_data_fields** | [**List[AmICitedGA4PersonalDataField]**](AmICitedGA4PersonalDataField.md) |  | 
**leftover_event_params** | **str** |  | 
**dropped_data** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ga4_settings_response import AmICitedGA4SettingsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4SettingsResponse from a JSON string
am_i_cited_ga4_settings_response_instance = AmICitedGA4SettingsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4SettingsResponse.to_json())

# convert the object into a dict
am_i_cited_ga4_settings_response_dict = am_i_cited_ga4_settings_response_instance.to_dict()
# create an instance of AmICitedGA4SettingsResponse from a dict
am_i_cited_ga4_settings_response_from_dict = AmICitedGA4SettingsResponse.from_dict(am_i_cited_ga4_settings_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


