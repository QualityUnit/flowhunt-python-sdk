# GooglePPCCampaignResponse

One campaign and ad-group rollup.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**cost_micros** | **int** |  | 
**currency_code** | **str** |  | 
**conversions** | **float** |  | 
**conversions_value** | **float** |  | [optional] [default to 0]
**average_cpc_micros** | **int** |  | 
**impression_share** | **float** |  | [optional] [default to 0]
**campaign_id** | **str** |  | 
**campaign_name** | **str** |  | 
**ad_group_id** | **str** |  | 
**ad_group_name** | **str** |  | 

## Example

```python
from flowhunt.models.google_ppc_campaign_response import GooglePPCCampaignResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GooglePPCCampaignResponse from a JSON string
google_ppc_campaign_response_instance = GooglePPCCampaignResponse.from_json(json)
# print the JSON string representation of the object
print(GooglePPCCampaignResponse.to_json())

# convert the object into a dict
google_ppc_campaign_response_dict = google_ppc_campaign_response_instance.to_dict()
# create an instance of GooglePPCCampaignResponse from a dict
google_ppc_campaign_response_from_dict = GooglePPCCampaignResponse.from_dict(google_ppc_campaign_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


