# AmICitedPaidGapCoverageResponse

How much of the period's paid spend the visible terms account for.  The list is a floor, not a census: both networks withhold a large share of search terms, and without this figure a reader takes forty rows for the whole of their unmet demand.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency_code** | **str** |  | [optional] 
**paid_cost** | [**List[AmICitedPaidGapCurrencyResponse]**](AmICitedPaidGapCurrencyResponse.md) |  | [optional] 
**search_term_cost_micros** | **int** |  | [optional] 
**redacted_share** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_paid_gap_coverage_response import AmICitedPaidGapCoverageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPaidGapCoverageResponse from a JSON string
am_i_cited_paid_gap_coverage_response_instance = AmICitedPaidGapCoverageResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPaidGapCoverageResponse.to_json())

# convert the object into a dict
am_i_cited_paid_gap_coverage_response_dict = am_i_cited_paid_gap_coverage_response_instance.to_dict()
# create an instance of AmICitedPaidGapCoverageResponse from a dict
am_i_cited_paid_gap_coverage_response_from_dict = AmICitedPaidGapCoverageResponse.from_dict(am_i_cited_paid_gap_coverage_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


