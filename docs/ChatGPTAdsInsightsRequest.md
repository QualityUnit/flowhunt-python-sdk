# ChatGPTAdsInsightsRequest

An insights query, as the explorer builds it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**aggregation_level** | **str** | Which entity each row describes. | [optional] 
**campaign_id** | **str** | Scope to one campaign. | [optional] 
**ad_group_id** | **str** | Scope to one ad group. | [optional] 
**ad_id** | **str** | Scope to one ad. | [optional] 
**time_granularity** | **str** | Row bucketing. Defaults to daily. | [optional] 
**time_ranges** | **List[Dict[str, object]]** | Time ranges, e.g. [{\&quot;type\&quot;:\&quot;date_range\&quot;,\&quot;since\&quot;:\&quot;2026-07-01\&quot;,\&quot;until\&quot;:\&quot;2026-07-27\&quot;}]. The end must not be in the future — the API rejects today. Three types, and their field names differ: date_range since/until as YYYY-MM-DD, hour_range since/until as YYYY-MM-DDTHH (both take an optional IANA timezone), unix_range start/end as unix seconds. | [optional] 
**fields** | **List[str]** | Metric/metadata columns to project. Defaults to all six metrics, because the API returns impressions only when this is omitted. | [optional] 
**filters** | **List[Dict[str, object]]** | Filter objects, e.g. {\&quot;field\&quot;:\&quot;ctr\&quot;,\&quot;operator\&quot;:\&quot;LESS_THAN\&quot;,\&quot;value\&quot;:0.005}. Operators: IN, GREATER_THAN, LESS_THAN. | [optional] 
**sort** | **List[Dict[str, object]]** | Sort objects, e.g. {\&quot;field\&quot;:\&quot;spend\&quot;,\&quot;direction\&quot;:\&quot;desc\&quot;}. | [optional] 
**segments** | **List[str]** | Breakdown dimension. The API allows at most one. | [optional] 
**includes** | **List[str]** | Expansions that surface zero-impression rows. zero_impression_products requires segments&#x3D;[&#39;product&#39;]; the group order the API also demands is added server-side. | [optional] 
**limit** | **int** | Rows per page. | [optional] 
**after** | **str** | Cursor from a previous last_id. | [optional] 
**before** | **str** | Cursor from a previous first_id. | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_insights_request import ChatGPTAdsInsightsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsInsightsRequest from a JSON string
chat_gpt_ads_insights_request_instance = ChatGPTAdsInsightsRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsInsightsRequest.to_json())

# convert the object into a dict
chat_gpt_ads_insights_request_dict = chat_gpt_ads_insights_request_instance.to_dict()
# create an instance of ChatGPTAdsInsightsRequest from a dict
chat_gpt_ads_insights_request_from_dict = ChatGPTAdsInsightsRequest.from_dict(chat_gpt_ads_insights_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


