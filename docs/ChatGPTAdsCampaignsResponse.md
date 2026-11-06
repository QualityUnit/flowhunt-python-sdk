# ChatGPTAdsCampaignsResponse

One cursor page of campaigns.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | **List[Dict[str, object]]** | Campaign objects. | [optional] 
**count** | **int** | Campaigns in this page. | [optional] 
**first_id** | **str** | Cursor for &#x60;before&#x60;. | [optional] 
**last_id** | **str** | Cursor for &#x60;after&#x60;. | [optional] 
**has_more** | **bool** | Whether another page is available. | [optional] [default to False]

## Example

```python
from flowhunt.models.chat_gpt_ads_campaigns_response import ChatGPTAdsCampaignsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsCampaignsResponse from a JSON string
chat_gpt_ads_campaigns_response_instance = ChatGPTAdsCampaignsResponse.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsCampaignsResponse.to_json())

# convert the object into a dict
chat_gpt_ads_campaigns_response_dict = chat_gpt_ads_campaigns_response_instance.to_dict()
# create an instance of ChatGPTAdsCampaignsResponse from a dict
chat_gpt_ads_campaigns_response_from_dict = ChatGPTAdsCampaignsResponse.from_dict(chat_gpt_ads_campaigns_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


