# AmICitedContributionStep

One layer of the ladder: what it cost, and what fraction of revenue that was.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **str** |  | 
**cost_micros** | **int** |  | 
**share_of_revenue** | **float** |  | 
**running_micros** | **int** | The contribution margin remaining once this step is taken out. | 
**unpriced** | **bool** | True on the step for sales that have no purchase price. Its cost is a stand-in, not money the shop spent. | 
**share_of_goods_revenue** | **float** | The step&#39;s cost as a share of goods revenue. Set only on the product cost step and the step for sales with no purchase price, and null when there is no goods revenue. | 

## Example

```python
from flowhunt.models.am_i_cited_contribution_step import AmICitedContributionStep

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedContributionStep from a JSON string
am_i_cited_contribution_step_instance = AmICitedContributionStep.from_json(json)
# print the JSON string representation of the object
print(AmICitedContributionStep.to_json())

# convert the object into a dict
am_i_cited_contribution_step_dict = am_i_cited_contribution_step_instance.to_dict()
# create an instance of AmICitedContributionStep from a dict
am_i_cited_contribution_step_from_dict = AmICitedContributionStep.from_dict(am_i_cited_contribution_step_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


