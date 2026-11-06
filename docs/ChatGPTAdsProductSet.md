# ChatGPTAdsProductSet

Which products from a feed an ad group advertises.  Only meaningful for a `mode=product_feed` campaign; the API rejects it elsewhere. A set with no filters is the whole feed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_feed_id** | **str** | The feed ID shown in Ads Manager under Feeds, and it must be the feed the campaign is linked to. Entered rather than picked because the public API has no endpoint that lists feeds. | 
**filters** | [**List[ChatGPTAdsProductFilter]**](ChatGPTAdsProductFilter.md) | Conditions a product must satisfy, at most one per field — which caps the list at the number of filterable fields. | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_product_set import ChatGPTAdsProductSet

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsProductSet from a JSON string
chat_gpt_ads_product_set_instance = ChatGPTAdsProductSet.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsProductSet.to_json())

# convert the object into a dict
chat_gpt_ads_product_set_dict = chat_gpt_ads_product_set_instance.to_dict()
# create an instance of ChatGPTAdsProductSet from a dict
chat_gpt_ads_product_set_from_dict = ChatGPTAdsProductSet.from_dict(chat_gpt_ads_product_set_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


