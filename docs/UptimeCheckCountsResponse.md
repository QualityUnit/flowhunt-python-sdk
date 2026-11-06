# UptimeCheckCountsResponse

Per-monitor check counts over the last 24h, keyed by monitor id.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**counts** | **Dict[str, int]** |  | [optional] 
**failures** | **Dict[str, int]** |  | [optional] 

## Example

```python
from flowhunt.models.uptime_check_counts_response import UptimeCheckCountsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeCheckCountsResponse from a JSON string
uptime_check_counts_response_instance = UptimeCheckCountsResponse.from_json(json)
# print the JSON string representation of the object
print(UptimeCheckCountsResponse.to_json())

# convert the object into a dict
uptime_check_counts_response_dict = uptime_check_counts_response_instance.to_dict()
# create an instance of UptimeCheckCountsResponse from a dict
uptime_check_counts_response_from_dict = UptimeCheckCountsResponse.from_dict(uptime_check_counts_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


