# AmICitedWeekdayEffectiveness

Ad delivery and revenue outcomes for one weekday.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**weekday** | **int** | Monday is 0 and Sunday is 6. | 
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**orders** | **int** |  | 
**revenue_micros** | **int** |  | 
**profit_micros** | **int** |  | 
**ctr** | **float** |  | 
**cpo_micros** | **float** |  | 
**roas** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_weekday_effectiveness import AmICitedWeekdayEffectiveness

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedWeekdayEffectiveness from a JSON string
am_i_cited_weekday_effectiveness_instance = AmICitedWeekdayEffectiveness.from_json(json)
# print the JSON string representation of the object
print(AmICitedWeekdayEffectiveness.to_json())

# convert the object into a dict
am_i_cited_weekday_effectiveness_dict = am_i_cited_weekday_effectiveness_instance.to_dict()
# create an instance of AmICitedWeekdayEffectiveness from a dict
am_i_cited_weekday_effectiveness_from_dict = AmICitedWeekdayEffectiveness.from_dict(am_i_cited_weekday_effectiveness_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


