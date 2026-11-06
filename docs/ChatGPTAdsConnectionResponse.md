# ChatGPTAdsConnectionResponse

Whether the workspace is connected, plus the ad account when it is.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected** | **bool** | Whether a ChatGPT Ads integration exists for the workspace. | 
**ad_account_id** | **str** | The connected OpenAI ad account id. | [optional] 
**name** | **str** | Ad account display name. | [optional] 
**url** | **str** | Advertiser website. | [optional] 
**status** | **str** | Ad account status. | [optional] 
**timezone** | **str** | IANA timezone of the ad account. Insights ranges default to this so displayed numbers match OpenAI Ads Manager. | [optional] 
**currency_code** | **str** | Currency all monetary values are expressed in. | [optional] 
**review_status** | **str** | Ad account review outcome. | [optional] 
**preview_url** | **str** | Ad preview image URL. | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_connection_response import ChatGPTAdsConnectionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsConnectionResponse from a JSON string
chat_gpt_ads_connection_response_instance = ChatGPTAdsConnectionResponse.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsConnectionResponse.to_json())

# convert the object into a dict
chat_gpt_ads_connection_response_dict = chat_gpt_ads_connection_response_instance.to_dict()
# create an instance of ChatGPTAdsConnectionResponse from a dict
chat_gpt_ads_connection_response_from_dict = ChatGPTAdsConnectionResponse.from_dict(chat_gpt_ads_connection_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


