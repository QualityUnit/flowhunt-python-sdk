# PublicStatusIncidentSchema

One public incident timeline entry without internals.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**started_at** | **datetime** |  | 
**resolved_at** | **datetime** |  | [optional] 
**duration_seconds** | **int** |  | 
**affected_monitor_label** | **str** |  | 

## Example

```python
from flowhunt.models.public_status_incident_schema import PublicStatusIncidentSchema

# TODO update the JSON string below
json = "{}"
# create an instance of PublicStatusIncidentSchema from a JSON string
public_status_incident_schema_instance = PublicStatusIncidentSchema.from_json(json)
# print the JSON string representation of the object
print(PublicStatusIncidentSchema.to_json())

# convert the object into a dict
public_status_incident_schema_dict = public_status_incident_schema_instance.to_dict()
# create an instance of PublicStatusIncidentSchema from a dict
public_status_incident_schema_from_dict = PublicStatusIncidentSchema.from_dict(public_status_incident_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


