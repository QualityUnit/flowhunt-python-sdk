# ChatGPTAdsContextHintsRequest

The context hints an ad group should end up with.  The API replaces the whole array, so this is the complete desired list — adding, editing and removing a hint are all the same request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**context_hints** | **List[str]** | Targeting intent phrases, at most 2000. Send the full list; omitting an existing hint removes it. | 

## Example

```python
from flowhunt.models.chat_gpt_ads_context_hints_request import ChatGPTAdsContextHintsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsContextHintsRequest from a JSON string
chat_gpt_ads_context_hints_request_instance = ChatGPTAdsContextHintsRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsContextHintsRequest.to_json())

# convert the object into a dict
chat_gpt_ads_context_hints_request_dict = chat_gpt_ads_context_hints_request_instance.to_dict()
# create an instance of ChatGPTAdsContextHintsRequest from a dict
chat_gpt_ads_context_hints_request_from_dict = ChatGPTAdsContextHintsRequest.from_dict(chat_gpt_ads_context_hints_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


