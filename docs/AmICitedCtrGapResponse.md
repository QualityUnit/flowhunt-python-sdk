# AmICitedCtrGapResponse

One page of CTR-gap rows, ordered by the clicks the gap is costing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedCtrGapDateRangeResponse**](AmICitedCtrGapDateRangeResponse.md) |  | 
**comparison_date_range** | [**AmICitedCtrGapDateRangeResponse**](AmICitedCtrGapDateRangeResponse.md) |  | [optional] 
**altitude** | **str** |  | 
**platforms** | **List[str]** |  | [optional] 
**band** | [**AmICitedCtrGapBandResponse**](AmICitedCtrGapBandResponse.md) |  | 
**curve** | [**AmICitedCtrGapCurveResponse**](AmICitedCtrGapCurveResponse.md) |  | 
**serp_features_unknown** | **bool** |  | 
**items** | [**List[AmICitedCtrGapRowResponse]**](AmICitedCtrGapRowResponse.md) |  | [optional] 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ctr_gap_response import AmICitedCtrGapResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCtrGapResponse from a JSON string
am_i_cited_ctr_gap_response_instance = AmICitedCtrGapResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCtrGapResponse.to_json())

# convert the object into a dict
am_i_cited_ctr_gap_response_dict = am_i_cited_ctr_gap_response_instance.to_dict()
# create an instance of AmICitedCtrGapResponse from a dict
am_i_cited_ctr_gap_response_from_dict = AmICitedCtrGapResponse.from_dict(am_i_cited_ctr_gap_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


