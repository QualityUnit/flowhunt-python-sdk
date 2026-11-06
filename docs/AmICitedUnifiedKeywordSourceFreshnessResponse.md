# AmICitedUnifiedKeywordSourceFreshnessResponse

Date coverage and publication state for one mixed-report source.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**source** | **str** |  | 
**publication_state** | **str** |  | 
**eligible_cutoff** | **date** |  | [optional] 
**published_through** | **date** |  | [optional] 
**requested_start** | **date** |  | 
**requested_end** | **date** |  | 
**effective_start** | **date** |  | [optional] 
**effective_end** | **date** |  | [optional] 
**requested_comparison_start** | **date** |  | [optional] 
**requested_comparison_end** | **date** |  | [optional] 
**effective_comparison_start** | **date** |  | [optional] 
**effective_comparison_end** | **date** |  | [optional] 
**available** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_unified_keyword_source_freshness_response import AmICitedUnifiedKeywordSourceFreshnessResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedUnifiedKeywordSourceFreshnessResponse from a JSON string
am_i_cited_unified_keyword_source_freshness_response_instance = AmICitedUnifiedKeywordSourceFreshnessResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedUnifiedKeywordSourceFreshnessResponse.to_json())

# convert the object into a dict
am_i_cited_unified_keyword_source_freshness_response_dict = am_i_cited_unified_keyword_source_freshness_response_instance.to_dict()
# create an instance of AmICitedUnifiedKeywordSourceFreshnessResponse from a dict
am_i_cited_unified_keyword_source_freshness_response_from_dict = AmICitedUnifiedKeywordSourceFreshnessResponse.from_dict(am_i_cited_unified_keyword_source_freshness_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


