# AmICitedCreditSpendResponse

Shared AI Studio credits spent this period: warehouse queries vs the rest.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**warehouse_microcredits** | **int** |  | 
**other_microcredits** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_credit_spend_response import AmICitedCreditSpendResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCreditSpendResponse from a JSON string
am_i_cited_credit_spend_response_instance = AmICitedCreditSpendResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCreditSpendResponse.to_json())

# convert the object into a dict
am_i_cited_credit_spend_response_dict = am_i_cited_credit_spend_response_instance.to_dict()
# create an instance of AmICitedCreditSpendResponse from a dict
am_i_cited_credit_spend_response_from_dict = AmICitedCreditSpendResponse.from_dict(am_i_cited_credit_spend_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


