# AmICitedDowntimeDay

Down minutes on one calendar day in the shop timezone.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**down_minutes** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_downtime_day import AmICitedDowntimeDay

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDowntimeDay from a JSON string
am_i_cited_downtime_day_instance = AmICitedDowntimeDay.from_json(json)
# print the JSON string representation of the object
print(AmICitedDowntimeDay.to_json())

# convert the object into a dict
am_i_cited_downtime_day_dict = am_i_cited_downtime_day_instance.to_dict()
# create an instance of AmICitedDowntimeDay from a dict
am_i_cited_downtime_day_from_dict = AmICitedDowntimeDay.from_dict(am_i_cited_downtime_day_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


