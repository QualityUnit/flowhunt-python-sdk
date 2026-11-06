# AmICitedUnifiedKeywordOrganicMetricsResponse

Organic keyword totals; an unranked window has no average position.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**ctr** | **float** |  | 
**average_position** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_unified_keyword_organic_metrics_response import AmICitedUnifiedKeywordOrganicMetricsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedUnifiedKeywordOrganicMetricsResponse from a JSON string
am_i_cited_unified_keyword_organic_metrics_response_instance = AmICitedUnifiedKeywordOrganicMetricsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedUnifiedKeywordOrganicMetricsResponse.to_json())

# convert the object into a dict
am_i_cited_unified_keyword_organic_metrics_response_dict = am_i_cited_unified_keyword_organic_metrics_response_instance.to_dict()
# create an instance of AmICitedUnifiedKeywordOrganicMetricsResponse from a dict
am_i_cited_unified_keyword_organic_metrics_response_from_dict = AmICitedUnifiedKeywordOrganicMetricsResponse.from_dict(am_i_cited_unified_keyword_organic_metrics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


