# MmmJobStartRequest

Represent MmmJobStartRequest values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**idempotency_key** | **str** |  | 

## Example

```python
from flowhunt.models.mmm_job_start_request import MmmJobStartRequest

# TODO update the JSON string below
json = "{}"
# create an instance of MmmJobStartRequest from a JSON string
mmm_job_start_request_instance = MmmJobStartRequest.from_json(json)
# print the JSON string representation of the object
print(MmmJobStartRequest.to_json())

# convert the object into a dict
mmm_job_start_request_dict = mmm_job_start_request_instance.to_dict()
# create an instance of MmmJobStartRequest from a dict
mmm_job_start_request_from_dict = MmmJobStartRequest.from_dict(mmm_job_start_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


