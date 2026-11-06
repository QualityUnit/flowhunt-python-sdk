# GooglePPCCampaignsResponse

Read-only campaign and ad-group rollups.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[GooglePPCCampaignResponse]**](GooglePPCCampaignResponse.md) |  | 

## Example

```python
from flowhunt.models.google_ppc_campaigns_response import GooglePPCCampaignsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GooglePPCCampaignsResponse from a JSON string
google_ppc_campaigns_response_instance = GooglePPCCampaignsResponse.from_json(json)
# print the JSON string representation of the object
print(GooglePPCCampaignsResponse.to_json())

# convert the object into a dict
google_ppc_campaigns_response_dict = google_ppc_campaigns_response_instance.to_dict()
# create an instance of GooglePPCCampaignsResponse from a dict
google_ppc_campaigns_response_from_dict = GooglePPCCampaignsResponse.from_dict(google_ppc_campaigns_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


