# AmICitedUnifiedKeywordsResponse

One page of the unified cross-channel keyword table.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedReportDateRangeResponse**](AmICitedReportDateRangeResponse.md) |  | 
**comparison_date_range** | [**AmICitedReportDateRangeResponse**](AmICitedReportDateRangeResponse.md) |  | [optional] 
**platforms** | [**List[AmICitedUnifiedKeywordPlatformResponse]**](AmICitedUnifiedKeywordPlatformResponse.md) |  | [optional] 
**source_freshness** | [**List[AmICitedUnifiedKeywordSourceFreshnessResponse]**](AmICitedUnifiedKeywordSourceFreshnessResponse.md) |  | [optional] 
**items** | [**List[AmICitedUnifiedKeywordResponse]**](AmICitedUnifiedKeywordResponse.md) |  | [optional] 
**total** | **int** |  | 
**currencies** | **List[str]** |  | [optional] 
**mixed_currencies** | **bool** |  | [optional] [default to False]
**brand_split** | [**AmICitedUnifiedKeywordBrandSplitResponse**](AmICitedUnifiedKeywordBrandSplitResponse.md) |  | [optional] 
**intent_split** | [**List[AmICitedUnifiedKeywordIntentBucket]**](AmICitedUnifiedKeywordIntentBucket.md) |  | [optional] 
**organic_totals** | [**AmICitedUnifiedKeywordOrganicTotalsResponse**](AmICitedUnifiedKeywordOrganicTotalsResponse.md) |  | [optional] 
**brand_terms** | **List[str]** |  | [optional] 
**brand_terms_configured** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_unified_keywords_response import AmICitedUnifiedKeywordsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedUnifiedKeywordsResponse from a JSON string
am_i_cited_unified_keywords_response_instance = AmICitedUnifiedKeywordsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedUnifiedKeywordsResponse.to_json())

# convert the object into a dict
am_i_cited_unified_keywords_response_dict = am_i_cited_unified_keywords_response_instance.to_dict()
# create an instance of AmICitedUnifiedKeywordsResponse from a dict
am_i_cited_unified_keywords_response_from_dict = AmICitedUnifiedKeywordsResponse.from_dict(am_i_cited_unified_keywords_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


