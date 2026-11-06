# ChatGPTAdsConversionInsightsResponse

One cursor page of conversion-attribution insights.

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
from flowhunt.models.chat_gpt_ads_conversion_insights_response import ChatGPTAdsConversionInsightsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsConversionInsightsResponse from a JSON string
chat_gpt_ads_conversion_insights_response_instance = ChatGPTAdsConversionInsightsResponse.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsConversionInsightsResponse.to_json())

# convert the object into a dict
chat_gpt_ads_conversion_insights_response_dict = chat_gpt_ads_conversion_insights_response_instance.to_dict()
# create an instance of ChatGPTAdsConversionInsightsResponse from a dict
chat_gpt_ads_conversion_insights_response_from_dict = ChatGPTAdsConversionInsightsResponse.from_dict(chat_gpt_ads_conversion_insights_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


