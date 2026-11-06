# AmICitedEshopEntryProductPreview

One first purchase, and how many of the customers it won came back.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_name** | **str** |  | 
**customers** | **int** | Customers acquired in the window whose first order carried this product. | 
**repeat_customers** | **int** | How many of them reached a second order. Stated beside the cohort, never as a share alone: one in one and three hundred in six hundred are the same number and not the same finding. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_entry_product_preview import AmICitedEshopEntryProductPreview

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopEntryProductPreview from a JSON string
am_i_cited_eshop_entry_product_preview_instance = AmICitedEshopEntryProductPreview.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopEntryProductPreview.to_json())

# convert the object into a dict
am_i_cited_eshop_entry_product_preview_dict = am_i_cited_eshop_entry_product_preview_instance.to_dict()
# create an instance of AmICitedEshopEntryProductPreview from a dict
am_i_cited_eshop_entry_product_preview_from_dict = AmICitedEshopEntryProductPreview.from_dict(am_i_cited_eshop_entry_product_preview_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


