# LinkedInBudgetCampaignResponse

Carry one campaign's current settings, spend, and delivery signal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_id** | **str** |  | 
**campaign_name** | **str** |  | 
**group_id** | **str** |  | 
**group_name** | **str** |  | 
**status** | **str** |  | 
**serving_statuses** | **List[str]** |  | 
**objective_type** | **str** |  | 
**cost_type** | **str** |  | 
**daily_budget_micros** | **int** |  | 
**total_budget_micros** | **int** |  | 
**pacing_strategy** | **str** |  | 
**yesterday_spend_micros** | **int** |  | 
**trailing_7d_avg_spend_micros** | **float** |  | 
**daily_delivery_ratio** | **float** |  | 
**over_delivery** | **str** |  | 
**lifetime_spend_micros** | **int** |  | 
**remaining_budget_micros** | **int** |  | 
**runway_days** | **float** |  | 
**run_start** | **date** |  | 
**run_end** | **date** |  | 

## Example

```python
from flowhunt.models.linked_in_budget_campaign_response import LinkedInBudgetCampaignResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInBudgetCampaignResponse from a JSON string
linked_in_budget_campaign_response_instance = LinkedInBudgetCampaignResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInBudgetCampaignResponse.to_json())

# convert the object into a dict
linked_in_budget_campaign_response_dict = linked_in_budget_campaign_response_instance.to_dict()
# create an instance of LinkedInBudgetCampaignResponse from a dict
linked_in_budget_campaign_response_from_dict = LinkedInBudgetCampaignResponse.from_dict(linked_in_budget_campaign_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


