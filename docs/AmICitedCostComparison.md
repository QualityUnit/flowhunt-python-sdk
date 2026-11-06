# AmICitedCostComparison

One cost line in the selected window against the comparison window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**component** | **str** |  | 
**current_micros** | **int** |  | 
**previous_micros** | **int** |  | 
**change_micros** | **int** |  | 
**change_percent** | **float** | Null when the comparison window carried none of this cost. | 
**current_share** | **float** | Share of the selected window&#39;s revenue. Null with no revenue. | 
**previous_share** | **float** | Share of the comparison window&#39;s revenue. Null with no revenue. | 
**share_change_pp** | **float** | Change in share of revenue, in percentage points. | 

## Example

```python
from flowhunt.models.am_i_cited_cost_comparison import AmICitedCostComparison

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCostComparison from a JSON string
am_i_cited_cost_comparison_instance = AmICitedCostComparison.from_json(json)
# print the JSON string representation of the object
print(AmICitedCostComparison.to_json())

# convert the object into a dict
am_i_cited_cost_comparison_dict = am_i_cited_cost_comparison_instance.to_dict()
# create an instance of AmICitedCostComparison from a dict
am_i_cited_cost_comparison_from_dict = AmICitedCostComparison.from_dict(am_i_cited_cost_comparison_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


