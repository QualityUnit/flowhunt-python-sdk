# AmICitedSubLabelCost

One detail inside a custom marketing channel for the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sub_label** | **str** | Empty for rows recorded with no detail. | 
**spend_micros** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_sub_label_cost import AmICitedSubLabelCost

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSubLabelCost from a JSON string
am_i_cited_sub_label_cost_instance = AmICitedSubLabelCost.from_json(json)
# print the JSON string representation of the object
print(AmICitedSubLabelCost.to_json())

# convert the object into a dict
am_i_cited_sub_label_cost_dict = am_i_cited_sub_label_cost_instance.to_dict()
# create an instance of AmICitedSubLabelCost from a dict
am_i_cited_sub_label_cost_from_dict = AmICitedSubLabelCost.from_dict(am_i_cited_sub_label_cost_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


