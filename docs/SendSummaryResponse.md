# SendSummaryResponse

One past send and its deliveries counted by status.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**send_id** | **str** |  | 
**title** | **str** |  | 
**audience** | **Dict[str, object]** |  | 
**created_at** | **datetime** |  | 
**counts** | **Dict[str, int]** |  | [optional] 

## Example

```python
from flowhunt.models.send_summary_response import SendSummaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SendSummaryResponse from a JSON string
send_summary_response_instance = SendSummaryResponse.from_json(json)
# print the JSON string representation of the object
print(SendSummaryResponse.to_json())

# convert the object into a dict
send_summary_response_dict = send_summary_response_instance.to_dict()
# create an instance of SendSummaryResponse from a dict
send_summary_response_from_dict = SendSummaryResponse.from_dict(send_summary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


