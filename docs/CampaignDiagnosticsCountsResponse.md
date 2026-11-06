# CampaignDiagnosticsCountsResponse

How many campaigns carry each evidence status.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scale** | **int** |  | 
**test** | **int** |  | 
**stop_candidate** | **int** |  | 
**unavailable** | **int** |  | 

## Example

```python
from flowhunt.models.campaign_diagnostics_counts_response import CampaignDiagnosticsCountsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CampaignDiagnosticsCountsResponse from a JSON string
campaign_diagnostics_counts_response_instance = CampaignDiagnosticsCountsResponse.from_json(json)
# print the JSON string representation of the object
print(CampaignDiagnosticsCountsResponse.to_json())

# convert the object into a dict
campaign_diagnostics_counts_response_dict = campaign_diagnostics_counts_response_instance.to_dict()
# create an instance of CampaignDiagnosticsCountsResponse from a dict
campaign_diagnostics_counts_response_from_dict = CampaignDiagnosticsCountsResponse.from_dict(campaign_diagnostics_counts_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


