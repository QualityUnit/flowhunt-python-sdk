# AmICitedGA4SettingsUpdateRequest

Retention and attribution windows bounded by the warehouse maximum.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**retention_days** | **int** | Days of GA4 event history to retain (1 through 396) | 
**attribution_lookback_days** | **int** | Days before conversion eligible for GA4 attribution | 
**conversion_count_tolerance** | **int** | Allowed conversion-count delta | [optional] [default to 0]
**revenue_tolerance_micros** | **int** | Allowed attributed-revenue delta in micros | [optional] [default to 1]
**ad_cost_tolerance_micros** | **int** | Allowed imported ad-cost delta in micros | [optional] [default to 1]
**direct_unattributed_share_move_threshold** | **float** | Share movement that requires review | [optional] [default to 0.15]

## Example

```python
from flowhunt.models.am_i_cited_ga4_settings_update_request import AmICitedGA4SettingsUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4SettingsUpdateRequest from a JSON string
am_i_cited_ga4_settings_update_request_instance = AmICitedGA4SettingsUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4SettingsUpdateRequest.to_json())

# convert the object into a dict
am_i_cited_ga4_settings_update_request_dict = am_i_cited_ga4_settings_update_request_instance.to_dict()
# create an instance of AmICitedGA4SettingsUpdateRequest from a dict
am_i_cited_ga4_settings_update_request_from_dict = AmICitedGA4SettingsUpdateRequest.from_dict(am_i_cited_ga4_settings_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


