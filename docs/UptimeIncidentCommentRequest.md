# UptimeIncidentCommentRequest

Payload for setting/clearing a user comment on an incident.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**comment** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.uptime_incident_comment_request import UptimeIncidentCommentRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeIncidentCommentRequest from a JSON string
uptime_incident_comment_request_instance = UptimeIncidentCommentRequest.from_json(json)
# print the JSON string representation of the object
print(UptimeIncidentCommentRequest.to_json())

# convert the object into a dict
uptime_incident_comment_request_dict = uptime_incident_comment_request_instance.to_dict()
# create an instance of UptimeIncidentCommentRequest from a dict
uptime_incident_comment_request_from_dict = UptimeIncidentCommentRequest.from_dict(uptime_incident_comment_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


