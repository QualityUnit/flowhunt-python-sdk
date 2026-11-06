# AmICitedEshopSameItemRepeat

One product, and how many of its buyers bought it again.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **str** |  | 
**product_name** | **str** |  | 
**product_url** | **str** | The shop&#39;s page for the product, empty when the catalogue has none. | [optional] [default to '']
**customers** | **int** |  | 
**repeat_customers** | **int** |  | 
**repeat_share** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_same_item_repeat import AmICitedEshopSameItemRepeat

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSameItemRepeat from a JSON string
am_i_cited_eshop_same_item_repeat_instance = AmICitedEshopSameItemRepeat.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSameItemRepeat.to_json())

# convert the object into a dict
am_i_cited_eshop_same_item_repeat_dict = am_i_cited_eshop_same_item_repeat_instance.to_dict()
# create an instance of AmICitedEshopSameItemRepeat from a dict
am_i_cited_eshop_same_item_repeat_from_dict = AmICitedEshopSameItemRepeat.from_dict(am_i_cited_eshop_same_item_repeat_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


