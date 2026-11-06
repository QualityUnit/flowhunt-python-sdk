# AmICitedCampaignDiagnosticsResponse

The diagnostics for one comparable cohort of campaigns.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **date** |  | 
**end_date** | **date** |  | 
**currency_code** | **str** |  | 
**metric** | **str** |  | 
**ad_platform** | **str** |  | 
**available_platforms** | **List[str]** |  | 
**capabilities** | [**List[CampaignDiagnosticsCapabilityResponse]**](CampaignDiagnosticsCapabilityResponse.md) |  | 
**target_cpa_micros** | **float** |  | 
**target_source** | **str** |  | 
**method** | [**CampaignDiagnosticsMethodResponse**](CampaignDiagnosticsMethodResponse.md) |  | 
**window_includes_recent_days** | **bool** |  | 
**counts** | [**CampaignDiagnosticsCountsResponse**](CampaignDiagnosticsCountsResponse.md) |  | 
**reach** | [**CampaignDiagnosticsReachResponse**](CampaignDiagnosticsReachResponse.md) |  | 
**zero_acquisition_stop_spend_micros** | **float** |  | 
**boundaries** | [**List[CampaignDiagnosticsBoundaryResponse]**](CampaignDiagnosticsBoundaryResponse.md) |  | 
**campaigns** | [**List[CampaignDiagnosticResponse]**](CampaignDiagnosticResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_campaign_diagnostics_response import AmICitedCampaignDiagnosticsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCampaignDiagnosticsResponse from a JSON string
am_i_cited_campaign_diagnostics_response_instance = AmICitedCampaignDiagnosticsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCampaignDiagnosticsResponse.to_json())

# convert the object into a dict
am_i_cited_campaign_diagnostics_response_dict = am_i_cited_campaign_diagnostics_response_instance.to_dict()
# create an instance of AmICitedCampaignDiagnosticsResponse from a dict
am_i_cited_campaign_diagnostics_response_from_dict = AmICitedCampaignDiagnosticsResponse.from_dict(am_i_cited_campaign_diagnostics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


