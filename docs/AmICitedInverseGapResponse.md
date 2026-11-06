# AmICitedInverseGapResponse

Our cited URLs that rank poorly or not at all.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedCitationGapDateRangeResponse**](AmICitedCitationGapDateRangeResponse.md) |  | 
**comparison_date_range** | [**AmICitedCitationGapDateRangeResponse**](AmICitedCitationGapDateRangeResponse.md) |  | [optional] 
**platforms** | **List[str]** |  | [optional] 
**thresholds** | [**AmICitedInverseGapThresholdsResponse**](AmICitedInverseGapThresholdsResponse.md) |  | 
**independence_note** | **str** |  | 
**items** | [**List[AmICitedInverseGapRowResponse]**](AmICitedInverseGapRowResponse.md) |  | [optional] 
**total** | **int** |  | 
**sampled** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_inverse_gap_response import AmICitedInverseGapResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedInverseGapResponse from a JSON string
am_i_cited_inverse_gap_response_instance = AmICitedInverseGapResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedInverseGapResponse.to_json())

# convert the object into a dict
am_i_cited_inverse_gap_response_dict = am_i_cited_inverse_gap_response_instance.to_dict()
# create an instance of AmICitedInverseGapResponse from a dict
am_i_cited_inverse_gap_response_from_dict = AmICitedInverseGapResponse.from_dict(am_i_cited_inverse_gap_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


