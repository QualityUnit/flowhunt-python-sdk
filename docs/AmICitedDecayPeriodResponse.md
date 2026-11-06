# AmICitedDecayPeriodResponse

One side of the comparison: its window, its totals and what it covers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | **date** |  | 
**end** | **date** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**first_date** | **date** |  | [optional] 
**last_date** | **date** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_decay_period_response import AmICitedDecayPeriodResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDecayPeriodResponse from a JSON string
am_i_cited_decay_period_response_instance = AmICitedDecayPeriodResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedDecayPeriodResponse.to_json())

# convert the object into a dict
am_i_cited_decay_period_response_dict = am_i_cited_decay_period_response_instance.to_dict()
# create an instance of AmICitedDecayPeriodResponse from a dict
am_i_cited_decay_period_response_from_dict = AmICitedDecayPeriodResponse.from_dict(am_i_cited_decay_period_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


