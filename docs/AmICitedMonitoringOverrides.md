# AmICitedMonitoringOverrides

Prospective monitoring fields; omitted fields retain stored values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schedule** | [**AmICitedPromptSchedule**](AmICitedPromptSchedule.md) |  | [optional] 
**providers** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_monitoring_overrides import AmICitedMonitoringOverrides

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMonitoringOverrides from a JSON string
am_i_cited_monitoring_overrides_instance = AmICitedMonitoringOverrides.from_json(json)
# print the JSON string representation of the object
print(AmICitedMonitoringOverrides.to_json())

# convert the object into a dict
am_i_cited_monitoring_overrides_dict = am_i_cited_monitoring_overrides_instance.to_dict()
# create an instance of AmICitedMonitoringOverrides from a dict
am_i_cited_monitoring_overrides_from_dict = AmICitedMonitoringOverrides.from_dict(am_i_cited_monitoring_overrides_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


