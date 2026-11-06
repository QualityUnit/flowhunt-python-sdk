# AmICitedEshopCockpitResponse

What moved profit over thirty days, and what to do next.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**drivers** | [**List[AmICitedEshopProfitDriver]**](AmICitedEshopProfitDriver.md) |  | 
**missing_components** | **List[str]** |  | 
**residual_micros** | **float** | Should be zero. Anything else means the mart stopped adding up. | 
**total_change_micros** | **int** |  | 
**previous_profit_micros** | **int** |  | 
**current_profit_micros** | **int** |  | 
**observation_count** | **int** |  | 
**actions** | [**List[AmICitedEshopNextAction]**](AmICitedEshopNextAction.md) | Only rules that fired; a healthy shop is given nothing to do. | 
**currency_code** | **str** |  | 
**profit_windows** | [**List[AmICitedEshopProfitWindow]**](AmICitedEshopProfitWindow.md) |  | 
**plan** | [**AmICitedEshopProfitPlanComparison**](AmICitedEshopProfitPlanComparison.md) |  | 
**fixed_overhead_per_day_micros** | **int** |  | 
**fixed_overhead_per_day_basis** | **str** | A code naming where the per-day figure came from, not a sentence. | [optional] 
**credit_note_gross_micros** | **int** |  | 
**credit_note_gross_unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_cockpit_response import AmICitedEshopCockpitResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCockpitResponse from a JSON string
am_i_cited_eshop_cockpit_response_instance = AmICitedEshopCockpitResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCockpitResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_cockpit_response_dict = am_i_cited_eshop_cockpit_response_instance.to_dict()
# create an instance of AmICitedEshopCockpitResponse from a dict
am_i_cited_eshop_cockpit_response_from_dict = AmICitedEshopCockpitResponse.from_dict(am_i_cited_eshop_cockpit_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


