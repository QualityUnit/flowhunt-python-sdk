# AmICitedEshopSegmentMatrixResponse

The cross-tab of one axis against another, over the report's window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cells** | [**List[AmICitedEshopSegmentMatrixCell]**](AmICitedEshopSegmentMatrixCell.md) |  | 
**currency_code** | **str** |  | 
**segment_by** | **str** | The row axis -- the same value the &#x60;segment_by&#x60; query parameter accepts, echoed back rather than assumed by the page. | 
**split_by** | **str** | The column axis crossed against &#x60;segment_by&#x60;. | 
**row_axis_title** | **str** | &#x60;segment_by&#x60;&#39;s short name, for the header. | 
**row_axis_question** | **str** | The question &#x60;segment_by&#x60; answers. | 
**col_axis_title** | **str** | &#x60;split_by&#x60;&#39;s short name, for the header. | 
**col_axis_question** | **str** | The question &#x60;split_by&#x60; answers. | 
**row_axis_folded** | **bool** | True when &#x60;segment_by&#x60; held more than the 12 largest buckets by revenue and the remainder was folded into an &#x60;other&#x60; row on this axis. A folded &#x60;other&#x60; bucket is not drillable to a customer list, the same as the single-axis dynamic cap. | 
**col_axis_folded** | **bool** | The same folding flag as &#x60;row_axis_folded&#x60;, for &#x60;split_by&#x60;. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_segment_matrix_response import AmICitedEshopSegmentMatrixResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentMatrixResponse from a JSON string
am_i_cited_eshop_segment_matrix_response_instance = AmICitedEshopSegmentMatrixResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentMatrixResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_segment_matrix_response_dict = am_i_cited_eshop_segment_matrix_response_instance.to_dict()
# create an instance of AmICitedEshopSegmentMatrixResponse from a dict
am_i_cited_eshop_segment_matrix_response_from_dict = AmICitedEshopSegmentMatrixResponse.from_dict(am_i_cited_eshop_segment_matrix_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


