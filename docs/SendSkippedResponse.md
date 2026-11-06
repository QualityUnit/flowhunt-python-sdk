# SendSkippedResponse

Someone a send leaves out, and the reason to show the admin.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | **str** |  | 
**reason** | **str** |  | 

## Example

```python
from flowhunt.models.send_skipped_response import SendSkippedResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SendSkippedResponse from a JSON string
send_skipped_response_instance = SendSkippedResponse.from_json(json)
# print the JSON string representation of the object
print(SendSkippedResponse.to_json())

# convert the object into a dict
send_skipped_response_dict = send_skipped_response_instance.to_dict()
# create an instance of SendSkippedResponse from a dict
send_skipped_response_from_dict = SendSkippedResponse.from_dict(send_skipped_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


