# UptimeTransactionStepRequest

One ordered HTTP step in a transaction monitor request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**method** | **str** |  | 
**url** | **str** |  | 
**headers** | **Dict[str, str]** |  | [optional] 
**body** | **str** |  | [optional] 
**extract** | [**List[UptimeTransactionExtractRequest]**](UptimeTransactionExtractRequest.md) |  | [optional] 
**var_assert** | [**UptimeTransactionAssertRequest**](UptimeTransactionAssertRequest.md) |  | [optional] 

## Example

```python
from flowhunt.models.uptime_transaction_step_request import UptimeTransactionStepRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeTransactionStepRequest from a JSON string
uptime_transaction_step_request_instance = UptimeTransactionStepRequest.from_json(json)
# print the JSON string representation of the object
print(UptimeTransactionStepRequest.to_json())

# convert the object into a dict
uptime_transaction_step_request_dict = uptime_transaction_step_request_instance.to_dict()
# create an instance of UptimeTransactionStepRequest from a dict
uptime_transaction_step_request_from_dict = UptimeTransactionStepRequest.from_dict(uptime_transaction_step_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


