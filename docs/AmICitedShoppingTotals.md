# AmICitedShoppingTotals

Headline counts for the product cards shown in one window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**appearances** | **int** |  | 
**products** | **int** |  | 
**sellers** | **int** |  | 
**paid** | **int** |  | 
**prompts** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_shopping_totals import AmICitedShoppingTotals

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedShoppingTotals from a JSON string
am_i_cited_shopping_totals_instance = AmICitedShoppingTotals.from_json(json)
# print the JSON string representation of the object
print(AmICitedShoppingTotals.to_json())

# convert the object into a dict
am_i_cited_shopping_totals_dict = am_i_cited_shopping_totals_instance.to_dict()
# create an instance of AmICitedShoppingTotals from a dict
am_i_cited_shopping_totals_from_dict = AmICitedShoppingTotals.from_dict(am_i_cited_shopping_totals_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


