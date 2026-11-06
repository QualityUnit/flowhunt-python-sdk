# UptimeTransactionAssertRequest

Assertions attached to a transaction step request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status_codes** | **str** |  | [optional] [default to '2xx']
**keyword** | **str** |  | [optional] 
**keyword_must_be_absent** | **bool** |  | [optional] [default to False]
**max_response_ms** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.uptime_transaction_assert_request import UptimeTransactionAssertRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeTransactionAssertRequest from a JSON string
uptime_transaction_assert_request_instance = UptimeTransactionAssertRequest.from_json(json)
# print the JSON string representation of the object
print(UptimeTransactionAssertRequest.to_json())

# convert the object into a dict
uptime_transaction_assert_request_dict = uptime_transaction_assert_request_instance.to_dict()
# create an instance of UptimeTransactionAssertRequest from a dict
uptime_transaction_assert_request_from_dict = UptimeTransactionAssertRequest.from_dict(uptime_transaction_assert_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


