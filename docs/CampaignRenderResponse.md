# CampaignRenderResponse

Server-rendered HTML for an unqueued draft.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**html** | **str** |  | 

## Example

```python
from flowhunt.models.campaign_render_response import CampaignRenderResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CampaignRenderResponse from a JSON string
campaign_render_response_instance = CampaignRenderResponse.from_json(json)
# print the JSON string representation of the object
print(CampaignRenderResponse.to_json())

# convert the object into a dict
campaign_render_response_dict = campaign_render_response_instance.to_dict()
# create an instance of CampaignRenderResponse from a dict
campaign_render_response_from_dict = CampaignRenderResponse.from_dict(campaign_render_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


