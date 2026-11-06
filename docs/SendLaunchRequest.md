# SendLaunchRequest

A composed campaign and the audience to send it to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**product** | **str** |  | [optional] [default to 'S']
**blocks** | [**List[CampaignBlock]**](CampaignBlock.md) |  | 
**audience** | [**Audience**](Audience.md) |  | 

## Example

```python
from flowhunt.models.send_launch_request import SendLaunchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SendLaunchRequest from a JSON string
send_launch_request_instance = SendLaunchRequest.from_json(json)
# print the JSON string representation of the object
print(SendLaunchRequest.to_json())

# convert the object into a dict
send_launch_request_dict = send_launch_request_instance.to_dict()
# create an instance of SendLaunchRequest from a dict
send_launch_request_from_dict = SendLaunchRequest.from_dict(send_launch_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


