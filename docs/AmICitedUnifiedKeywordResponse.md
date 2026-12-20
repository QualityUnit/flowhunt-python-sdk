# AmICitedUnifiedKeywordResponse

One keyword's demand across every channel.  An empty channel list means the keyword drew no demand of that kind at all — a different statement from a list of zeros, which is why the warehouse stores those metrics as NULL rather than 0.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword_norm** | **str** |  | 
**keyword_raw** | **str** |  | 
**is_brand** | **bool** |  | 
**organic** | [**List[AmICitedUnifiedOrganicResponse]**](AmICitedUnifiedOrganicResponse.md) |  | [optional] 
**paid** | [**List[AmICitedUnifiedPaidResponse]**](AmICitedUnifiedPaidResponse.md) |  | [optional] 
**previous_organic_clicks** | **int** |  | [optional] 
**previous_organic_impressions** | **int** |  | [optional] 
**previous_paid_clicks** | **int** |  | [optional] 
**previous_paid_impressions** | **int** |  | [optional] 
**previous_paid_spend** | [**List[AmICitedUnifiedKeywordMoneyResponse]**](AmICitedUnifiedKeywordMoneyResponse.md) |  | [optional] 
**previous_organic_position** | **float** |  | [optional] 
**organic_clicks_change** | **float** |  | [optional] 
**revenue** | [**List[AmICitedUnifiedKeywordMoneyResponse]**](AmICitedUnifiedKeywordMoneyResponse.md) |  | [optional] 
**conversions** | **float** |  | [optional] 
**intent** | **str** |  | [optional] 
**intent_confidence** | **float** |  | [optional] 
**search_demand** | **int** |  | [optional] 
**search_demand_status** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_unified_keyword_response import AmICitedUnifiedKeywordResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedUnifiedKeywordResponse from a JSON string
am_i_cited_unified_keyword_response_instance = AmICitedUnifiedKeywordResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedUnifiedKeywordResponse.to_json())

# convert the object into a dict
am_i_cited_unified_keyword_response_dict = am_i_cited_unified_keyword_response_instance.to_dict()
# create an instance of AmICitedUnifiedKeywordResponse from a dict
am_i_cited_unified_keyword_response_from_dict = AmICitedUnifiedKeywordResponse.from_dict(am_i_cited_unified_keyword_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


