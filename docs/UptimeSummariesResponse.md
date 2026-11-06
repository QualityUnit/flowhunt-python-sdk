# UptimeSummariesResponse

Uptime summaries for each standard window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**summaries** | [**List[UptimeSummarySchema]**](UptimeSummarySchema.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.uptime_summaries_response import UptimeSummariesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeSummariesResponse from a JSON string
uptime_summaries_response_instance = UptimeSummariesResponse.from_json(json)
# print the JSON string representation of the object
print(UptimeSummariesResponse.to_json())

# convert the object into a dict
uptime_summaries_response_dict = uptime_summaries_response_instance.to_dict()
# create an instance of UptimeSummariesResponse from a dict
uptime_summaries_response_from_dict = UptimeSummariesResponse.from_dict(uptime_summaries_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


