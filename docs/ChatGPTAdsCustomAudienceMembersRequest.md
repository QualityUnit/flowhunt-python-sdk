# ChatGPTAdsCustomAudienceMembersRequest

Add or remove file-backed or inline audience members.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | **str** |  | 
**file_id** | **str** |  | [optional] 
**identifiers** | **List[Dict[str, str]]** |  | [optional] 
**expected_revision** | **int** |  | [optional] 
**idempotency_key** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_custom_audience_members_request import ChatGPTAdsCustomAudienceMembersRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsCustomAudienceMembersRequest from a JSON string
chat_gpt_ads_custom_audience_members_request_instance = ChatGPTAdsCustomAudienceMembersRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsCustomAudienceMembersRequest.to_json())

# convert the object into a dict
chat_gpt_ads_custom_audience_members_request_dict = chat_gpt_ads_custom_audience_members_request_instance.to_dict()
# create an instance of ChatGPTAdsCustomAudienceMembersRequest from a dict
chat_gpt_ads_custom_audience_members_request_from_dict = ChatGPTAdsCustomAudienceMembersRequest.from_dict(chat_gpt_ads_custom_audience_members_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


