# AmICitedPaidKeywordPagePairsResponse

One page of paid (keyword, page) pairs the domain already pays for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedPaidKeywordPagePairsDateRangeResponse**](AmICitedPaidKeywordPagePairsDateRangeResponse.md) |  | 
**platforms** | **List[str]** |  | [optional] 
**items** | [**List[AmICitedPaidKeywordPagePairResponse]**](AmICitedPaidKeywordPagePairResponse.md) |  | [optional] 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_paid_keyword_page_pairs_response import AmICitedPaidKeywordPagePairsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPaidKeywordPagePairsResponse from a JSON string
am_i_cited_paid_keyword_page_pairs_response_instance = AmICitedPaidKeywordPagePairsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPaidKeywordPagePairsResponse.to_json())

# convert the object into a dict
am_i_cited_paid_keyword_page_pairs_response_dict = am_i_cited_paid_keyword_page_pairs_response_instance.to_dict()
# create an instance of AmICitedPaidKeywordPagePairsResponse from a dict
am_i_cited_paid_keyword_page_pairs_response_from_dict = AmICitedPaidKeywordPagePairsResponse.from_dict(am_i_cited_paid_keyword_page_pairs_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


