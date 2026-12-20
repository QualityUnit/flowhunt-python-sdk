# ClarityPageResponse

One page, its visitors by source and device, its issues and priority.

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
**url** | **str** |  | 
**previous_sessions** | **int** |  | 
**previous_friction_rate** | **float** |  | 
**organic_sessions** | **int** |  | 
**ai_sessions** | **int** |  | 
**ai_active_seconds** | **float** |  | 
**other_active_seconds** | **float** |  | 
**mobile_sessions** | **int** |  | 
**mobile_friction_rate** | **float** |  | 
**mobile_scroll_depth** | **float** |  | 
**desktop_sessions** | **int** |  | 
**desktop_friction_rate** | **float** |  | 
**desktop_scroll_depth** | **float** |  | 
**signal_rates** | **Dict[str, float]** |  | 
**issues** | **List[str]** | friction_hotspot, friction_regressed, mobile_gap, ai_visitors_leave, script_errors, shallow_scroll | 
**priority** | **float** | Visitors who hit a frustration signal, search and AI visitors counted twice | 

## Example

```python
from flowhunt.models.clarity_page_response import ClarityPageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ClarityPageResponse from a JSON string
clarity_page_response_instance = ClarityPageResponse.from_json(json)
# print the JSON string representation of the object
print(ClarityPageResponse.to_json())

# convert the object into a dict
clarity_page_response_dict = clarity_page_response_instance.to_dict()
# create an instance of ClarityPageResponse from a dict
clarity_page_response_from_dict = ClarityPageResponse.from_dict(clarity_page_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


