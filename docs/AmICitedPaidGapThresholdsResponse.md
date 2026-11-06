# AmICitedPaidGapThresholdsResponse

The thresholds and brand rule the report was read under.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**min_impressions** | **int** |  | 
**min_cost_micros** | **int** |  | 
**include_brand** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_paid_gap_thresholds_response import AmICitedPaidGapThresholdsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPaidGapThresholdsResponse from a JSON string
am_i_cited_paid_gap_thresholds_response_instance = AmICitedPaidGapThresholdsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPaidGapThresholdsResponse.to_json())

# convert the object into a dict
am_i_cited_paid_gap_thresholds_response_dict = am_i_cited_paid_gap_thresholds_response_instance.to_dict()
# create an instance of AmICitedPaidGapThresholdsResponse from a dict
am_i_cited_paid_gap_thresholds_response_from_dict = AmICitedPaidGapThresholdsResponse.from_dict(am_i_cited_paid_gap_thresholds_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


