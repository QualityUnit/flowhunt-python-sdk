# AmICitedCtrGapSegmentResponse

The segment one row's expectation was taken from, and its sample size.  Without it the expected CTR is an unattributable number: a rate fitted on one directory's own traffic and one fitted on the whole site look identical once rendered, and fitting per segment is pointless if the reader cannot tell which they got.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**level** | **str** |  | 
**platform** | **str** |  | [optional] 
**country** | **str** |  | [optional] 
**device** | **str** |  | [optional] 
**directory** | **str** |  | [optional] 
**sample_impressions** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ctr_gap_segment_response import AmICitedCtrGapSegmentResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCtrGapSegmentResponse from a JSON string
am_i_cited_ctr_gap_segment_response_instance = AmICitedCtrGapSegmentResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCtrGapSegmentResponse.to_json())

# convert the object into a dict
am_i_cited_ctr_gap_segment_response_dict = am_i_cited_ctr_gap_segment_response_instance.to_dict()
# create an instance of AmICitedCtrGapSegmentResponse from a dict
am_i_cited_ctr_gap_segment_response_from_dict = AmICitedCtrGapSegmentResponse.from_dict(am_i_cited_ctr_gap_segment_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


