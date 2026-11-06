# LinkedInBudgetGroupResponse

Carry one campaign group's current budget and projected runway.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_id** | **str** |  | 
**campaign_name** | **str** |  | 
**status** | **str** |  | 
**serving_statuses** | **List[str]** |  | 
**total_budget_micros** | **int** |  | 
**daily_budget_micros** | **int** |  | 
**lifetime_spend_micros** | **int** |  | 
**remaining_budget_micros** | **int** |  | 
**trailing_7d_avg_spend_micros** | **float** |  | 
**runway_days** | **float** |  | 
**run_start** | **date** |  | 
**run_end** | **date** |  | 
**budget_signal** | **str** |  | 

## Example

```python
from flowhunt.models.linked_in_budget_group_response import LinkedInBudgetGroupResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInBudgetGroupResponse from a JSON string
linked_in_budget_group_response_instance = LinkedInBudgetGroupResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInBudgetGroupResponse.to_json())

# convert the object into a dict
linked_in_budget_group_response_dict = linked_in_budget_group_response_instance.to_dict()
# create an instance of LinkedInBudgetGroupResponse from a dict
linked_in_budget_group_response_from_dict = LinkedInBudgetGroupResponse.from_dict(linked_in_budget_group_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


