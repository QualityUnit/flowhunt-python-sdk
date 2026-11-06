# CampaignDiagnosticsCapabilityResponse

What one platform's data supports: whole or fractional conversions, reach.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ad_platform** | **str** |  | 
**platform_conversions** | **str** |  | 
**period_reach** | **bool** |  | 

## Example

```python
from flowhunt.models.campaign_diagnostics_capability_response import CampaignDiagnosticsCapabilityResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CampaignDiagnosticsCapabilityResponse from a JSON string
campaign_diagnostics_capability_response_instance = CampaignDiagnosticsCapabilityResponse.from_json(json)
# print the JSON string representation of the object
print(CampaignDiagnosticsCapabilityResponse.to_json())

# convert the object into a dict
campaign_diagnostics_capability_response_dict = campaign_diagnostics_capability_response_instance.to_dict()
# create an instance of CampaignDiagnosticsCapabilityResponse from a dict
campaign_diagnostics_capability_response_from_dict = CampaignDiagnosticsCapabilityResponse.from_dict(campaign_diagnostics_capability_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


