# AmICitedAlertChannels

Configured digest destinations; no caller-supplied URLs are accepted.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**in_app** | **bool** |  | [optional] [default to True]
**email** | **bool** |  | [optional] [default to True]
**slack** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_alert_channels import AmICitedAlertChannels

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAlertChannels from a JSON string
am_i_cited_alert_channels_instance = AmICitedAlertChannels.from_json(json)
# print the JSON string representation of the object
print(AmICitedAlertChannels.to_json())

# convert the object into a dict
am_i_cited_alert_channels_dict = am_i_cited_alert_channels_instance.to_dict()
# create an instance of AmICitedAlertChannels from a dict
am_i_cited_alert_channels_from_dict = AmICitedAlertChannels.from_dict(am_i_cited_alert_channels_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


