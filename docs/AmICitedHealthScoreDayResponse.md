# AmICitedHealthScoreDayResponse

The health score of one checked day.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**check_date** | **date** |  | 
**score** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_health_score_day_response import AmICitedHealthScoreDayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedHealthScoreDayResponse from a JSON string
am_i_cited_health_score_day_response_instance = AmICitedHealthScoreDayResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedHealthScoreDayResponse.to_json())

# convert the object into a dict
am_i_cited_health_score_day_response_dict = am_i_cited_health_score_day_response_instance.to_dict()
# create an instance of AmICitedHealthScoreDayResponse from a dict
am_i_cited_health_score_day_response_from_dict = AmICitedHealthScoreDayResponse.from_dict(am_i_cited_health_score_day_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


