# SendLaunchResponse

A launched send. Its emails go out in the background.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**eligible** | [**List[SendRecipientResponse]**](SendRecipientResponse.md) |  | [optional] [default to []]
**skipped** | [**List[SendSkippedResponse]**](SendSkippedResponse.md) |  | [optional] [default to []]
**eligible_count** | **int** |  | [optional] [default to 0]
**skipped_count** | **int** |  | [optional] [default to 0]
**send_id** | **str** |  | 

## Example

```python
from flowhunt.models.send_launch_response import SendLaunchResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SendLaunchResponse from a JSON string
send_launch_response_instance = SendLaunchResponse.from_json(json)
# print the JSON string representation of the object
print(SendLaunchResponse.to_json())

# convert the object into a dict
send_launch_response_dict = send_launch_response_instance.to_dict()
# create an instance of SendLaunchResponse from a dict
send_launch_response_from_dict = SendLaunchResponse.from_dict(send_launch_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


