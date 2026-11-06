# RecentChecksResponse

A page of individual checks, newest first, with the total match count.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checks** | [**List[RecentCheckSchema]**](RecentCheckSchema.md) |  | [optional] [default to []]
**total** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.recent_checks_response import RecentChecksResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RecentChecksResponse from a JSON string
recent_checks_response_instance = RecentChecksResponse.from_json(json)
# print the JSON string representation of the object
print(RecentChecksResponse.to_json())

# convert the object into a dict
recent_checks_response_dict = recent_checks_response_instance.to_dict()
# create an instance of RecentChecksResponse from a dict
recent_checks_response_from_dict = RecentChecksResponse.from_dict(recent_checks_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


