# AmICitedQueryCoverageRowResponse

One page: its real clicks, and the share a query can be named for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **str** |  | 
**platform** | **str** |  | 
**page_clicks** | **int** |  | 
**page_impressions** | **int** |  | 
**named_clicks** | **int** |  | 
**named_impressions** | **int** |  | 
**hidden_clicks** | **int** |  | 
**coverage** | **float** |  | [optional] 
**named_queries** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.am_i_cited_query_coverage_row_response import AmICitedQueryCoverageRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedQueryCoverageRowResponse from a JSON string
am_i_cited_query_coverage_row_response_instance = AmICitedQueryCoverageRowResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedQueryCoverageRowResponse.to_json())

# convert the object into a dict
am_i_cited_query_coverage_row_response_dict = am_i_cited_query_coverage_row_response_instance.to_dict()
# create an instance of AmICitedQueryCoverageRowResponse from a dict
am_i_cited_query_coverage_row_response_from_dict = AmICitedQueryCoverageRowResponse.from_dict(am_i_cited_query_coverage_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


