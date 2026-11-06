# RankingsWeekResponse

The published week a response's numbers come from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**week_start** | **date** |  | 
**label** | **str** | ISO week, as in the dated API URLs: 2026-W42. | 
**data_to** | **date** | The last day the numbers cover. | 
**published_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.rankings_week_response import RankingsWeekResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RankingsWeekResponse from a JSON string
rankings_week_response_instance = RankingsWeekResponse.from_json(json)
# print the JSON string representation of the object
print(RankingsWeekResponse.to_json())

# convert the object into a dict
rankings_week_response_dict = rankings_week_response_instance.to_dict()
# create an instance of RankingsWeekResponse from a dict
rankings_week_response_from_dict = RankingsWeekResponse.from_dict(rankings_week_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


