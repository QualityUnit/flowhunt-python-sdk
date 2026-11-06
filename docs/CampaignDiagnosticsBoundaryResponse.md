# CampaignDiagnosticsBoundaryResponse

The scale and stop CPA cut-offs at one spend value.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**spend** | **float** |  | 
**scale_max_cpa** | **float** |  | 
**stop_min_cpa** | **float** |  | 

## Example

```python
from flowhunt.models.campaign_diagnostics_boundary_response import CampaignDiagnosticsBoundaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CampaignDiagnosticsBoundaryResponse from a JSON string
campaign_diagnostics_boundary_response_instance = CampaignDiagnosticsBoundaryResponse.from_json(json)
# print the JSON string representation of the object
print(CampaignDiagnosticsBoundaryResponse.to_json())

# convert the object into a dict
campaign_diagnostics_boundary_response_dict = campaign_diagnostics_boundary_response_instance.to_dict()
# create an instance of CampaignDiagnosticsBoundaryResponse from a dict
campaign_diagnostics_boundary_response_from_dict = CampaignDiagnosticsBoundaryResponse.from_dict(campaign_diagnostics_boundary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


