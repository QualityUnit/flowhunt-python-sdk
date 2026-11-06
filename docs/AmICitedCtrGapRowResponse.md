# AmICitedCtrGapRowResponse

One query or page earning less than this site's curve at its rank.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dimension** | **str** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**position** | **float** |  | 
**ctr** | **float** |  | 
**expected_ctr** | **float** |  | 
**recoverable_clicks** | **float** |  | 
**segment** | [**AmICitedCtrGapSegmentResponse**](AmICitedCtrGapSegmentResponse.md) |  | 
**previous_ctr** | **float** |  | [optional] 
**ctr_change** | **float** |  | [optional] 
**intent** | **str** |  | [optional] 
**intent_confidence** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_ctr_gap_row_response import AmICitedCtrGapRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCtrGapRowResponse from a JSON string
am_i_cited_ctr_gap_row_response_instance = AmICitedCtrGapRowResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCtrGapRowResponse.to_json())

# convert the object into a dict
am_i_cited_ctr_gap_row_response_dict = am_i_cited_ctr_gap_row_response_instance.to_dict()
# create an instance of AmICitedCtrGapRowResponse from a dict
am_i_cited_ctr_gap_row_response_from_dict = AmICitedCtrGapRowResponse.from_dict(am_i_cited_ctr_gap_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


