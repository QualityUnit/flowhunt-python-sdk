# AmICitedMonitoringAllowanceItem

Used, limit and remaining units of one response allowance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**used** | **int** |  | 
**limit** | **int** |  | 
**remaining** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_monitoring_allowance_item import AmICitedMonitoringAllowanceItem

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMonitoringAllowanceItem from a JSON string
am_i_cited_monitoring_allowance_item_instance = AmICitedMonitoringAllowanceItem.from_json(json)
# print the JSON string representation of the object
print(AmICitedMonitoringAllowanceItem.to_json())

# convert the object into a dict
am_i_cited_monitoring_allowance_item_dict = am_i_cited_monitoring_allowance_item_instance.to_dict()
# create an instance of AmICitedMonitoringAllowanceItem from a dict
am_i_cited_monitoring_allowance_item_from_dict = AmICitedMonitoringAllowanceItem.from_dict(am_i_cited_monitoring_allowance_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


