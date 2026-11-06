# AmICitedAuthorityCorrelationResponse

Authority against rank: two heatmaps, a scatter, and what they rest on.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedAuthorityCorrelationDateRangeResponse**](AmICitedAuthorityCorrelationDateRangeResponse.md) |  | 
**coverage** | [**AmICitedAuthorityCoverageResponse**](AmICitedAuthorityCoverageResponse.md) |  | 
**bands** | [**AmICitedAuthorityBandsResponse**](AmICitedAuthorityBandsResponse.md) |  | 
**authority_heatmap** | [**List[AmICitedAuthorityCorrelationCellResponse]**](AmICitedAuthorityCorrelationCellResponse.md) |  | [optional] 
**backlinks_heatmap** | [**List[AmICitedAuthorityCorrelationCellResponse]**](AmICitedAuthorityCorrelationCellResponse.md) |  | [optional] 
**referring_domains_heatmap** | [**List[AmICitedAuthorityCorrelationCellResponse]**](AmICitedAuthorityCorrelationCellResponse.md) |  | [optional] 
**points** | [**List[AmICitedAuthorityHostResponse]**](AmICitedAuthorityHostResponse.md) |  | [optional] 
**authority_correlation** | **float** |  | [optional] 
**backlinks_correlation** | **float** |  | [optional] 
**referring_domains_correlation** | **float** |  | [optional] 
**correlation_matrix** | [**List[AmICitedAuthorityCorrelationPairResponse]**](AmICitedAuthorityCorrelationPairResponse.md) |  | [optional] 
**matrix_metrics** | **List[str]** |  | [optional] 
**min_pairs_for_correlation** | **int** |  | 
**items** | [**List[AmICitedAuthorityHostResponse]**](AmICitedAuthorityHostResponse.md) |  | [optional] 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_authority_correlation_response import AmICitedAuthorityCorrelationResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAuthorityCorrelationResponse from a JSON string
am_i_cited_authority_correlation_response_instance = AmICitedAuthorityCorrelationResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAuthorityCorrelationResponse.to_json())

# convert the object into a dict
am_i_cited_authority_correlation_response_dict = am_i_cited_authority_correlation_response_instance.to_dict()
# create an instance of AmICitedAuthorityCorrelationResponse from a dict
am_i_cited_authority_correlation_response_from_dict = AmICitedAuthorityCorrelationResponse.from_dict(am_i_cited_authority_correlation_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


