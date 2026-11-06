# AmICitedAuthorityCorrelationCellResponse

One heatmap cell: how many hosts fell in this pair of bands.  `band_x` is always a position band and `band_y` the metric's, so both heatmaps share an x axis and can be read against each other.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**band_x** | **str** |  | 
**band_y** | **str** |  | 
**pairs** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_authority_correlation_cell_response import AmICitedAuthorityCorrelationCellResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAuthorityCorrelationCellResponse from a JSON string
am_i_cited_authority_correlation_cell_response_instance = AmICitedAuthorityCorrelationCellResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAuthorityCorrelationCellResponse.to_json())

# convert the object into a dict
am_i_cited_authority_correlation_cell_response_dict = am_i_cited_authority_correlation_cell_response_instance.to_dict()
# create an instance of AmICitedAuthorityCorrelationCellResponse from a dict
am_i_cited_authority_correlation_cell_response_from_dict = AmICitedAuthorityCorrelationCellResponse.from_dict(am_i_cited_authority_correlation_cell_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


