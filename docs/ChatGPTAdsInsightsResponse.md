# ChatGPTAdsInsightsResponse

One cursor page of insights rows.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | **List[Dict[str, object]]** | Insights rows. Keys depend on aggregation level and segment; hierarchical names arrive flat (campaign_id) and nested (campaign.id). | [optional] 
**count** | **int** | Rows in this page. | [optional] 
**first_id** | **str** | Cursor for paging backwards via &#x60;before&#x60;. | [optional] 
**last_id** | **str** | Cursor for paging forwards via &#x60;after&#x60;. | [optional] 
**has_more** | **bool** | Whether another page is available. | [optional] [default to False]

## Example

```python
from flowhunt.models.chat_gpt_ads_insights_response import ChatGPTAdsInsightsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsInsightsResponse from a JSON string
chat_gpt_ads_insights_response_instance = ChatGPTAdsInsightsResponse.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsInsightsResponse.to_json())

# convert the object into a dict
chat_gpt_ads_insights_response_dict = chat_gpt_ads_insights_response_instance.to_dict()
# create an instance of ChatGPTAdsInsightsResponse from a dict
chat_gpt_ads_insights_response_from_dict = ChatGPTAdsInsightsResponse.from_dict(chat_gpt_ads_insights_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


