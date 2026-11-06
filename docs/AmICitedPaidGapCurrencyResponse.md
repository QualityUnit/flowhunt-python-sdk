# AmICitedPaidGapCurrencyResponse

One account currency's paid spend over the period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency_code** | **str** |  | 
**cost_micros** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_paid_gap_currency_response import AmICitedPaidGapCurrencyResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPaidGapCurrencyResponse from a JSON string
am_i_cited_paid_gap_currency_response_instance = AmICitedPaidGapCurrencyResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPaidGapCurrencyResponse.to_json())

# convert the object into a dict
am_i_cited_paid_gap_currency_response_dict = am_i_cited_paid_gap_currency_response_instance.to_dict()
# create an instance of AmICitedPaidGapCurrencyResponse from a dict
am_i_cited_paid_gap_currency_response_from_dict = AmICitedPaidGapCurrencyResponse.from_dict(am_i_cited_paid_gap_currency_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


