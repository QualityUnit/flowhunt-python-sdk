# ChatGPTAdsFeedProductsUpdateRequest

Product field updates for one feed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**products** | **List[Dict[str, object]]** |  | 

## Example

```python
from flowhunt.models.chat_gpt_ads_feed_products_update_request import ChatGPTAdsFeedProductsUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsFeedProductsUpdateRequest from a JSON string
chat_gpt_ads_feed_products_update_request_instance = ChatGPTAdsFeedProductsUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsFeedProductsUpdateRequest.to_json())

# convert the object into a dict
chat_gpt_ads_feed_products_update_request_dict = chat_gpt_ads_feed_products_update_request_instance.to_dict()
# create an instance of ChatGPTAdsFeedProductsUpdateRequest from a dict
chat_gpt_ads_feed_products_update_request_from_dict = ChatGPTAdsFeedProductsUpdateRequest.from_dict(chat_gpt_ads_feed_products_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


