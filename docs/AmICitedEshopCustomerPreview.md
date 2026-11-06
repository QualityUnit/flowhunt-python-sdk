# AmICitedEshopCustomerPreview

How many customers the shop has, and how many came back.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customers** | **int** | Every customer the shop has, not the window&#39;s buyers: &#39;how many do we have&#39; is a question about the shop. | 
**repeat_customers** | **int** |  | 
**monetary_micros** | **int** |  | 
**repeat_share** | **float** | Null with no customers — a share of nobody, not zero. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_customer_preview import AmICitedEshopCustomerPreview

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCustomerPreview from a JSON string
am_i_cited_eshop_customer_preview_instance = AmICitedEshopCustomerPreview.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCustomerPreview.to_json())

# convert the object into a dict
am_i_cited_eshop_customer_preview_dict = am_i_cited_eshop_customer_preview_instance.to_dict()
# create an instance of AmICitedEshopCustomerPreview from a dict
am_i_cited_eshop_customer_preview_from_dict = AmICitedEshopCustomerPreview.from_dict(am_i_cited_eshop_customer_preview_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


