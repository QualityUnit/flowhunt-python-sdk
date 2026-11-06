# AmICitedQueryCoverageSummaryResponse

The window's per-engine coverage, for a report header's one sentence.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedQueryCoverageDateRangeResponse**](AmICitedQueryCoverageDateRangeResponse.md) |  | 
**platforms** | **List[str]** |  | [optional] 
**coverage** | [**List[AmICitedPlatformCoverageResponse]**](AmICitedPlatformCoverageResponse.md) |  | [optional] 
**warnings** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_query_coverage_summary_response import AmICitedQueryCoverageSummaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedQueryCoverageSummaryResponse from a JSON string
am_i_cited_query_coverage_summary_response_instance = AmICitedQueryCoverageSummaryResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedQueryCoverageSummaryResponse.to_json())

# convert the object into a dict
am_i_cited_query_coverage_summary_response_dict = am_i_cited_query_coverage_summary_response_instance.to_dict()
# create an instance of AmICitedQueryCoverageSummaryResponse from a dict
am_i_cited_query_coverage_summary_response_from_dict = AmICitedQueryCoverageSummaryResponse.from_dict(am_i_cited_query_coverage_summary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


