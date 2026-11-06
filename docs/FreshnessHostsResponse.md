# FreshnessHostsResponse

The freshness leaderboard, our domain first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**own_host** | **str** |  | 
**hosts** | [**List[FreshnessHostSchema]**](FreshnessHostSchema.md) |  | 

## Example

```python
from flowhunt.models.freshness_hosts_response import FreshnessHostsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FreshnessHostsResponse from a JSON string
freshness_hosts_response_instance = FreshnessHostsResponse.from_json(json)
# print the JSON string representation of the object
print(FreshnessHostsResponse.to_json())

# convert the object into a dict
freshness_hosts_response_dict = freshness_hosts_response_instance.to_dict()
# create an instance of FreshnessHostsResponse from a dict
freshness_hosts_response_from_dict = FreshnessHostsResponse.from_dict(freshness_hosts_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


