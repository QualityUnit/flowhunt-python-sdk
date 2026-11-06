# AmICitedPaidGapsResponse

One page of paid-proven gaps, ordered by cumulative historic spend.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedPaidGapDateRangeResponse**](AmICitedPaidGapDateRangeResponse.md) |  | 
**comparison_date_range** | [**AmICitedPaidGapDateRangeResponse**](AmICitedPaidGapDateRangeResponse.md) |  | [optional] 
**thresholds** | [**AmICitedPaidGapThresholdsResponse**](AmICitedPaidGapThresholdsResponse.md) |  | 
**coverage** | [**AmICitedPaidGapCoverageResponse**](AmICitedPaidGapCoverageResponse.md) |  | 
**platforms** | **List[str]** |  | [optional] 
**items** | [**List[AmICitedPaidGapRowResponse]**](AmICitedPaidGapRowResponse.md) |  | [optional] 
**total** | **int** |  | 
**credits_charged** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.am_i_cited_paid_gaps_response import AmICitedPaidGapsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPaidGapsResponse from a JSON string
am_i_cited_paid_gaps_response_instance = AmICitedPaidGapsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPaidGapsResponse.to_json())

# convert the object into a dict
am_i_cited_paid_gaps_response_dict = am_i_cited_paid_gaps_response_instance.to_dict()
# create an instance of AmICitedPaidGapsResponse from a dict
am_i_cited_paid_gaps_response_from_dict = AmICitedPaidGapsResponse.from_dict(am_i_cited_paid_gaps_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


