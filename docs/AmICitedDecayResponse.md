# AmICitedDecayResponse

The click change between two periods, attributed and reconciled.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**altitude** | [**DecayAltitude**](DecayAltitude.md) |  | 
**direction** | [**DecayDirection**](DecayDirection.md) |  | 
**current_period** | [**AmICitedDecayPeriodResponse**](AmICitedDecayPeriodResponse.md) |  | 
**prior_period** | [**AmICitedDecayPeriodResponse**](AmICitedDecayPeriodResponse.md) |  | 
**delta_clicks** | **int** |  | 
**totals** | [**AmICitedDecayTotalsResponse**](AmICitedDecayTotalsResponse.md) |  | 
**loss_split** | [**AmICitedDecaySplitResponse**](AmICitedDecaySplitResponse.md) |  | 
**gain_split** | [**AmICitedDecaySplitResponse**](AmICitedDecaySplitResponse.md) |  | 
**rows** | [**List[AmICitedDecayRowResponse]**](AmICitedDecayRowResponse.md) |  | [optional] 
**total** | **int** |  | [optional] [default to 0]
**ctr_by_rank** | [**List[AmICitedDecayRankPointResponse]**](AmICitedDecayRankPointResponse.md) |  | [optional] 
**curve** | [**AmICitedDecayCurveResponse**](AmICitedDecayCurveResponse.md) |  | 
**warnings** | [**List[DecayWarning]**](DecayWarning.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_decay_response import AmICitedDecayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDecayResponse from a JSON string
am_i_cited_decay_response_instance = AmICitedDecayResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedDecayResponse.to_json())

# convert the object into a dict
am_i_cited_decay_response_dict = am_i_cited_decay_response_instance.to_dict()
# create an instance of AmICitedDecayResponse from a dict
am_i_cited_decay_response_from_dict = AmICitedDecayResponse.from_dict(am_i_cited_decay_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


