# AmICitedQueryCoverageResponse

One page of per-page coverage rows, with the window's own totals.  The totals are the summary's, carried on the same response rather than fetched beside it: a header stating one window's coverage above a table read over another is the defect this report is about.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedQueryCoverageDateRangeResponse**](AmICitedQueryCoverageDateRangeResponse.md) |  | 
**platforms** | **List[str]** |  | [optional] 
**coverage** | [**List[AmICitedPlatformCoverageResponse]**](AmICitedPlatformCoverageResponse.md) |  | [optional] 
**warnings** | **List[str]** |  | [optional] 
**directory** | **str** |  | [optional] 
**items** | [**List[AmICitedQueryCoverageRowResponse]**](AmICitedQueryCoverageRowResponse.md) |  | [optional] 
**total** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.am_i_cited_query_coverage_response import AmICitedQueryCoverageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedQueryCoverageResponse from a JSON string
am_i_cited_query_coverage_response_instance = AmICitedQueryCoverageResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedQueryCoverageResponse.to_json())

# convert the object into a dict
am_i_cited_query_coverage_response_dict = am_i_cited_query_coverage_response_instance.to_dict()
# create an instance of AmICitedQueryCoverageResponse from a dict
am_i_cited_query_coverage_response_from_dict = AmICitedQueryCoverageResponse.from_dict(am_i_cited_query_coverage_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


