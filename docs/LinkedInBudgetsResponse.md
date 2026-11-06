# LinkedInBudgetsResponse

Carry current LinkedIn campaign and campaign-group budget health.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] 
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**snapshot_date** | **date** |  | 
**campaigns** | [**List[LinkedInBudgetCampaignResponse]**](LinkedInBudgetCampaignResponse.md) |  | 
**groups** | [**List[LinkedInBudgetGroupResponse]**](LinkedInBudgetGroupResponse.md) |  | 

## Example

```python
from flowhunt.models.linked_in_budgets_response import LinkedInBudgetsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInBudgetsResponse from a JSON string
linked_in_budgets_response_instance = LinkedInBudgetsResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInBudgetsResponse.to_json())

# convert the object into a dict
linked_in_budgets_response_dict = linked_in_budgets_response_instance.to_dict()
# create an instance of LinkedInBudgetsResponse from a dict
linked_in_budgets_response_from_dict = LinkedInBudgetsResponse.from_dict(linked_in_budgets_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


