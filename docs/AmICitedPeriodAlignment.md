# AmICitedPeriodAlignment

One calendar bucket's spend and demand shares with nullable ad observation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**period** | **str** | Day of month 1-31, or a YYYY-MM month. | 
**spend_micros** | **int** | Null means no imported ad observation; it does not mean zero spend. | 
**orders** | **int** |  | 
**revenue_micros** | **int** |  | 
**spend_share** | **float** |  | 
**order_share** | **float** |  | 
**share_gap** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_period_alignment import AmICitedPeriodAlignment

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPeriodAlignment from a JSON string
am_i_cited_period_alignment_instance = AmICitedPeriodAlignment.from_json(json)
# print the JSON string representation of the object
print(AmICitedPeriodAlignment.to_json())

# convert the object into a dict
am_i_cited_period_alignment_dict = am_i_cited_period_alignment_instance.to_dict()
# create an instance of AmICitedPeriodAlignment from a dict
am_i_cited_period_alignment_from_dict = AmICitedPeriodAlignment.from_dict(am_i_cited_period_alignment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


