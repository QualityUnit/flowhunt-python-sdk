# FreshnessRecheckResponse

Acknowledgement that a manual re-check was charged and enqueued.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**scheduled** | **bool** |  | 
**requested_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.freshness_recheck_response import FreshnessRecheckResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FreshnessRecheckResponse from a JSON string
freshness_recheck_response_instance = FreshnessRecheckResponse.from_json(json)
# print the JSON string representation of the object
print(FreshnessRecheckResponse.to_json())

# convert the object into a dict
freshness_recheck_response_dict = freshness_recheck_response_instance.to_dict()
# create an instance of FreshnessRecheckResponse from a dict
freshness_recheck_response_from_dict = FreshnessRecheckResponse.from_dict(freshness_recheck_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


