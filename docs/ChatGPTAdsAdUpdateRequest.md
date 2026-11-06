# ChatGPTAdsAdUpdateRequest

Fields of an existing ad that the API lets you change.  The creative is all-or-nothing and must carry its `type` and a `file_id`: sending `creative.title` alone is rejected with \"Missing required parameter: 'creative.type'\", and a complete creative without a file is rejected with \"creative.file_id is required unless the campaign is product_feed or creative.type is product_ad_template\". Both verified live.  So a creative edit reuses the ad's current `file_id` — the single-ad read returns it — unless `image_url` is given, in which case the new image is uploaded first. Editing a creative sends the ad back to review (`review_status` returns to `in_review`), which the caller is told about rather than left to discover.  An ad cannot be moved between ad groups (`ad_group_id` is rejected).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**creative_type** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**body** | **str** |  | [optional] 
**target_url** | **str** |  | [optional] 
**price** | **str** | A literal price or the {{product.price}} template token. | [optional] 
**image_url** | **str** | A new creative image by URL. Omit both this and file_id to keep the current image. | [optional] 
**file_id** | **str** | A file_id already returned by the upload endpoint, when the new image came from the browser rather than a URL. | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_ad_update_request import ChatGPTAdsAdUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsAdUpdateRequest from a JSON string
chat_gpt_ads_ad_update_request_instance = ChatGPTAdsAdUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsAdUpdateRequest.to_json())

# convert the object into a dict
chat_gpt_ads_ad_update_request_dict = chat_gpt_ads_ad_update_request_instance.to_dict()
# create an instance of ChatGPTAdsAdUpdateRequest from a dict
chat_gpt_ads_ad_update_request_from_dict = ChatGPTAdsAdUpdateRequest.from_dict(chat_gpt_ads_ad_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


