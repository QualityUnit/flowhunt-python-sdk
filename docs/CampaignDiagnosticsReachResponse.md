# CampaignDiagnosticsReachResponse

The reach cohort: its window, medians and whether quadrants apply.  Reach is stored for 7, 30 and 90-day windows only; a selected window of another length has ``window_days`` null and no reach for any campaign.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**window_days** | **int** |  | 
**supported_window_days** | **List[int]** |  | 
**median_cpmr_micros** | **float** |  | 
**median_cpa_micros** | **float** |  | 
**split_cpa_micros** | **float** |  | 
**cohort_size** | **int** |  | 
**quadrants_available** | **bool** |  | 

## Example

```python
from flowhunt.models.campaign_diagnostics_reach_response import CampaignDiagnosticsReachResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CampaignDiagnosticsReachResponse from a JSON string
campaign_diagnostics_reach_response_instance = CampaignDiagnosticsReachResponse.from_json(json)
# print the JSON string representation of the object
print(CampaignDiagnosticsReachResponse.to_json())

# convert the object into a dict
campaign_diagnostics_reach_response_dict = campaign_diagnostics_reach_response_instance.to_dict()
# create an instance of CampaignDiagnosticsReachResponse from a dict
campaign_diagnostics_reach_response_from_dict = CampaignDiagnosticsReachResponse.from_dict(campaign_diagnostics_reach_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


