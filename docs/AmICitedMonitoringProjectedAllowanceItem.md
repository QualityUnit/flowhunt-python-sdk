# AmICitedMonitoringProjectedAllowanceItem

Allowance plus the projected future use and whether it exceeds the limit.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**used** | **int** |  | 
**limit** | **int** |  | 
**remaining** | **int** |  | 
**future** | **int** |  | 
**projected_total** | **int** |  | 
**exceeds** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_monitoring_projected_allowance_item import AmICitedMonitoringProjectedAllowanceItem

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMonitoringProjectedAllowanceItem from a JSON string
am_i_cited_monitoring_projected_allowance_item_instance = AmICitedMonitoringProjectedAllowanceItem.from_json(json)
# print the JSON string representation of the object
print(AmICitedMonitoringProjectedAllowanceItem.to_json())

# convert the object into a dict
am_i_cited_monitoring_projected_allowance_item_dict = am_i_cited_monitoring_projected_allowance_item_instance.to_dict()
# create an instance of AmICitedMonitoringProjectedAllowanceItem from a dict
am_i_cited_monitoring_projected_allowance_item_from_dict = AmICitedMonitoringProjectedAllowanceItem.from_dict(am_i_cited_monitoring_projected_allowance_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


