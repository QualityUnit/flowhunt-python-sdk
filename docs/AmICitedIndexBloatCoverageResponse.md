# AmICitedIndexBloatCoverageResponse

How much of the returned page carries an index verdict.  Without this the reader cannot tell \"not indexed\" from \"not asked\", and those are opposite conclusions.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**with_verdict** | **int** |  | 
**without_verdict** | **int** |  | 
**inspected_now** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_index_bloat_coverage_response import AmICitedIndexBloatCoverageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIndexBloatCoverageResponse from a JSON string
am_i_cited_index_bloat_coverage_response_instance = AmICitedIndexBloatCoverageResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedIndexBloatCoverageResponse.to_json())

# convert the object into a dict
am_i_cited_index_bloat_coverage_response_dict = am_i_cited_index_bloat_coverage_response_instance.to_dict()
# create an instance of AmICitedIndexBloatCoverageResponse from a dict
am_i_cited_index_bloat_coverage_response_from_dict = AmICitedIndexBloatCoverageResponse.from_dict(am_i_cited_index_bloat_coverage_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


