# CampaignDiagnosticsMethodResponse

The evidence model and its parameters, for labelling the result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **str** |  | 
**alpha** | **float** |  | 
**min_peer_cohort** | **int** |  | 

## Example

```python
from flowhunt.models.campaign_diagnostics_method_response import CampaignDiagnosticsMethodResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CampaignDiagnosticsMethodResponse from a JSON string
campaign_diagnostics_method_response_instance = CampaignDiagnosticsMethodResponse.from_json(json)
# print the JSON string representation of the object
print(CampaignDiagnosticsMethodResponse.to_json())

# convert the object into a dict
campaign_diagnostics_method_response_dict = campaign_diagnostics_method_response_instance.to_dict()
# create an instance of CampaignDiagnosticsMethodResponse from a dict
campaign_diagnostics_method_response_from_dict = CampaignDiagnosticsMethodResponse.from_dict(campaign_diagnostics_method_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


