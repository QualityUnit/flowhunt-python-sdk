# AmICitedContributionLadder

Revenue down to company profit for the whole window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**revenue_micros** | **int** |  | 
**steps** | [**List[AmICitedContributionStep]**](AmICitedContributionStep.md) |  | 
**company_profit_micros** | **int** |  | 
**reconciles** | **bool** | Whether the listed costs and profit account for the whole of revenue. | 
**cost_covered_revenue_micros** | **int** | Goods revenue whose purchase price was measured. | 
**cost_estimated_revenue_micros** | **int** | Goods revenue whose cost was estimated from the assumed margin. | 
**cost_missing_revenue_micros** | **int** | Goods revenue with no purchase price. It is left out of product cost and shown as its own step. | 

## Example

```python
from flowhunt.models.am_i_cited_contribution_ladder import AmICitedContributionLadder

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedContributionLadder from a JSON string
am_i_cited_contribution_ladder_instance = AmICitedContributionLadder.from_json(json)
# print the JSON string representation of the object
print(AmICitedContributionLadder.to_json())

# convert the object into a dict
am_i_cited_contribution_ladder_dict = am_i_cited_contribution_ladder_instance.to_dict()
# create an instance of AmICitedContributionLadder from a dict
am_i_cited_contribution_ladder_from_dict = AmICitedContributionLadder.from_dict(am_i_cited_contribution_ladder_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


