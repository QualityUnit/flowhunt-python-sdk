# ChatGPTAdsCustomAudienceMergeRequest

Merge two to 64 ready audiences.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**custom_audience_ids** | **List[str]** |  | 
**idempotency_key** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_custom_audience_merge_request import ChatGPTAdsCustomAudienceMergeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsCustomAudienceMergeRequest from a JSON string
chat_gpt_ads_custom_audience_merge_request_instance = ChatGPTAdsCustomAudienceMergeRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsCustomAudienceMergeRequest.to_json())

# convert the object into a dict
chat_gpt_ads_custom_audience_merge_request_dict = chat_gpt_ads_custom_audience_merge_request_instance.to_dict()
# create an instance of ChatGPTAdsCustomAudienceMergeRequest from a dict
chat_gpt_ads_custom_audience_merge_request_from_dict = ChatGPTAdsCustomAudienceMergeRequest.from_dict(chat_gpt_ads_custom_audience_merge_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


