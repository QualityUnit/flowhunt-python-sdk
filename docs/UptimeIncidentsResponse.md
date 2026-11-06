# UptimeIncidentsResponse

The incident timeline.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**incidents** | [**List[UptimeIncidentSchema]**](UptimeIncidentSchema.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.uptime_incidents_response import UptimeIncidentsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeIncidentsResponse from a JSON string
uptime_incidents_response_instance = UptimeIncidentsResponse.from_json(json)
# print the JSON string representation of the object
print(UptimeIncidentsResponse.to_json())

# convert the object into a dict
uptime_incidents_response_dict = uptime_incidents_response_instance.to_dict()
# create an instance of UptimeIncidentsResponse from a dict
uptime_incidents_response_from_dict = UptimeIncidentsResponse.from_dict(uptime_incidents_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


