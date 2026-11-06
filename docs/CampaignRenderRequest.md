# CampaignRenderRequest

A draft to render for preview. No audience — nothing is queued.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**product** | **str** |  | [optional] [default to 'S']
**blocks** | [**List[CampaignBlock]**](CampaignBlock.md) |  | 

## Example

```python
from flowhunt.models.campaign_render_request import CampaignRenderRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CampaignRenderRequest from a JSON string
campaign_render_request_instance = CampaignRenderRequest.from_json(json)
# print the JSON string representation of the object
print(CampaignRenderRequest.to_json())

# convert the object into a dict
campaign_render_request_dict = campaign_render_request_instance.to_dict()
# create an instance of CampaignRenderRequest from a dict
campaign_render_request_from_dict = CampaignRenderRequest.from_dict(campaign_render_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


