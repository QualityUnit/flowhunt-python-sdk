# UptimeTransactionExtractRequest

One extraction rule in a transaction step request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var** | **str** |  | 
**var_from** | **str** |  | 
**path** | **str** |  | 

## Example

```python
from flowhunt.models.uptime_transaction_extract_request import UptimeTransactionExtractRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeTransactionExtractRequest from a JSON string
uptime_transaction_extract_request_instance = UptimeTransactionExtractRequest.from_json(json)
# print the JSON string representation of the object
print(UptimeTransactionExtractRequest.to_json())

# convert the object into a dict
uptime_transaction_extract_request_dict = uptime_transaction_extract_request_instance.to_dict()
# create an instance of UptimeTransactionExtractRequest from a dict
uptime_transaction_extract_request_from_dict = UptimeTransactionExtractRequest.from_dict(uptime_transaction_extract_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


