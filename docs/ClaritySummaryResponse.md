# ClaritySummaryResponse

Site totals with AI-assistant and organic-search visitors.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sessions** | **int** |  | 
**friction_rate** | **float** |  | 
**frustrated_sessions** | **int** |  | 
**scroll_depth** | **float** |  | 
**active_seconds** | **float** |  | 
**engagement_seconds** | **float** |  | 
**pages_per_session** | **float** |  | 
**ai_sessions** | **int** |  | 
**organic_sessions** | **int** |  | 
**bot_sessions** | **int** |  | 

## Example

```python
from flowhunt.models.clarity_summary_response import ClaritySummaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ClaritySummaryResponse from a JSON string
clarity_summary_response_instance = ClaritySummaryResponse.from_json(json)
# print the JSON string representation of the object
print(ClaritySummaryResponse.to_json())

# convert the object into a dict
clarity_summary_response_dict = clarity_summary_response_instance.to_dict()
# create an instance of ClaritySummaryResponse from a dict
clarity_summary_response_from_dict = ClaritySummaryResponse.from_dict(clarity_summary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


