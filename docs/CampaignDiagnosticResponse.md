# CampaignDiagnosticResponse

One campaign's figures, evidence, reach position and recommendation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ad_platform** | **str** |  | 
**campaign_id** | **str** |  | 
**campaign_name** | **str** |  | 
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**acquisitions** | **float** |  | 
**cpa_micros** | **float** |  | 
**cpa_lower_micros** | **float** |  | 
**cpa_upper_micros** | **float** |  | 
**evidence_status** | **str** |  | 
**evidence_reason** | **str** |  | 
**reach** | **int** |  | 
**cpmr_micros** | **float** |  | 
**reach_group** | **str** |  | 
**reach_reason** | **str** |  | 
**recommendation** | **str** |  | 

## Example

```python
from flowhunt.models.campaign_diagnostic_response import CampaignDiagnosticResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CampaignDiagnosticResponse from a JSON string
campaign_diagnostic_response_instance = CampaignDiagnosticResponse.from_json(json)
# print the JSON string representation of the object
print(CampaignDiagnosticResponse.to_json())

# convert the object into a dict
campaign_diagnostic_response_dict = campaign_diagnostic_response_instance.to_dict()
# create an instance of CampaignDiagnosticResponse from a dict
campaign_diagnostic_response_from_dict = CampaignDiagnosticResponse.from_dict(campaign_diagnostic_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


