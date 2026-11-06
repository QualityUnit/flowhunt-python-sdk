# AmICitedPaidKeywordPagePairResponse

One (keyword, page) pair a domain pays for, aggregated over the requested window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword_raw** | **str** |  | 
**keyword_norm** | **str** |  | 
**page** | **str** |  | 
**currency_code** | **str** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**cost_micros** | **int** |  | 
**conversions** | **float** |  | 
**average_cpc_micros** | **int** |  | 
**source** | **str** |  | 
**ambiguous** | **bool** |  | [optional] [default to False]
**intent** | **str** |  | [optional] 
**intent_confidence** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_paid_keyword_page_pair_response import AmICitedPaidKeywordPagePairResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPaidKeywordPagePairResponse from a JSON string
am_i_cited_paid_keyword_page_pair_response_instance = AmICitedPaidKeywordPagePairResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPaidKeywordPagePairResponse.to_json())

# convert the object into a dict
am_i_cited_paid_keyword_page_pair_response_dict = am_i_cited_paid_keyword_page_pair_response_instance.to_dict()
# create an instance of AmICitedPaidKeywordPagePairResponse from a dict
am_i_cited_paid_keyword_page_pair_response_from_dict = AmICitedPaidKeywordPagePairResponse.from_dict(am_i_cited_paid_keyword_page_pair_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


