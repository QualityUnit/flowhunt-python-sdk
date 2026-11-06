# AmICitedEshopSegmentMatrixCell

One populated cell of the grid.  A combination nobody falls into is never a row in ``cells`` -- absent, not a zero -- so a reader must not fill one in on this response's behalf.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**row_segment** | **str** | This cell&#39;s bucket on the &#x60;segment_by&#x60; axis. | 
**col_segment** | **str** | This cell&#39;s bucket on the &#x60;split_by&#x60; axis. | 
**customers** | **int** |  | 
**monetary_micros** | **int** |  | 
**contribution_micros** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_segment_matrix_cell import AmICitedEshopSegmentMatrixCell

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentMatrixCell from a JSON string
am_i_cited_eshop_segment_matrix_cell_instance = AmICitedEshopSegmentMatrixCell.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentMatrixCell.to_json())

# convert the object into a dict
am_i_cited_eshop_segment_matrix_cell_dict = am_i_cited_eshop_segment_matrix_cell_instance.to_dict()
# create an instance of AmICitedEshopSegmentMatrixCell from a dict
am_i_cited_eshop_segment_matrix_cell_from_dict = AmICitedEshopSegmentMatrixCell.from_dict(am_i_cited_eshop_segment_matrix_cell_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


