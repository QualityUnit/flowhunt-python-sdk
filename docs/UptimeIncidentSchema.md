# UptimeIncidentSchema

One downtime episode for the incident timeline.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**incident_id** | **str** |  | 
**monitor_id** | **str** |  | 
**url** | **str** |  | 
**started_at** | **datetime** |  | 
**resolved_at** | **datetime** |  | [optional] 
**duration_seconds** | **int** |  | 
**is_open** | **bool** |  | 
**cause** | **str** |  | [optional] 
**status_code_at_open** | **int** |  | [optional] 
**comment** | **str** |  | [optional] 
**acknowledged_at** | **datetime** |  | [optional] 
**acknowledged_by_email** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.uptime_incident_schema import UptimeIncidentSchema

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeIncidentSchema from a JSON string
uptime_incident_schema_instance = UptimeIncidentSchema.from_json(json)
# print the JSON string representation of the object
print(UptimeIncidentSchema.to_json())

# convert the object into a dict
uptime_incident_schema_dict = uptime_incident_schema_instance.to_dict()
# create an instance of UptimeIncidentSchema from a dict
uptime_incident_schema_from_dict = UptimeIncidentSchema.from_dict(uptime_incident_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


