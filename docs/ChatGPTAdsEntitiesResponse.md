# ChatGPTAdsEntitiesResponse

One cursor page of ad groups or ads.  Kept loose like the insights rows: the API returns different keys per resource, and the drill-down tables read them by name.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | **List[Dict[str, object]]** | Ad group or ad objects. | [optional] 
**count** | **int** | Rows in this page. | [optional] 
**first_id** | **str** | Cursor for &#x60;before&#x60;. | [optional] 
**last_id** | **str** | Cursor for &#x60;after&#x60;. | [optional] 
**has_more** | **bool** | Whether another page is available. | [optional] [default to False]

## Example

```python
from flowhunt.models.chat_gpt_ads_entities_response import ChatGPTAdsEntitiesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsEntitiesResponse from a JSON string
chat_gpt_ads_entities_response_instance = ChatGPTAdsEntitiesResponse.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsEntitiesResponse.to_json())

# convert the object into a dict
chat_gpt_ads_entities_response_dict = chat_gpt_ads_entities_response_instance.to_dict()
# create an instance of ChatGPTAdsEntitiesResponse from a dict
chat_gpt_ads_entities_response_from_dict = ChatGPTAdsEntitiesResponse.from_dict(chat_gpt_ads_entities_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


