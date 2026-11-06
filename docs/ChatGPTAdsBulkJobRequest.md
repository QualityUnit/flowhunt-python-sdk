# ChatGPTAdsBulkJobRequest

A bulk mutation job. Always applied — there is no dry-run mode.  The API's `validate_only` is deliberately not exposed: it validates each operation's *shape*, not that the target exists (an operation aimed at a missing id still comes back `validated`, verified live), so it read as a safety gate it never was. Omitting the field commits the job, which is also verified live.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**operations** | [**List[ChatGPTAdsBulkOperation]**](ChatGPTAdsBulkOperation.md) |  | 
**partial_failure** | **bool** | Keep going after a failed operation, as the API defaults to. | [optional] [default to True]
**idempotency_key** | **str** | Sent as the job&#39;s Idempotency-Key, so a retry cannot double-apply. | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_bulk_job_request import ChatGPTAdsBulkJobRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsBulkJobRequest from a JSON string
chat_gpt_ads_bulk_job_request_instance = ChatGPTAdsBulkJobRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsBulkJobRequest.to_json())

# convert the object into a dict
chat_gpt_ads_bulk_job_request_dict = chat_gpt_ads_bulk_job_request_instance.to_dict()
# create an instance of ChatGPTAdsBulkJobRequest from a dict
chat_gpt_ads_bulk_job_request_from_dict = ChatGPTAdsBulkJobRequest.from_dict(chat_gpt_ads_bulk_job_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


