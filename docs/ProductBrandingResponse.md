# ProductBrandingResponse

One product the campaign header can be branded as.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**slug** | **str** |  | 
**name** | **str** |  | 

## Example

```python
from flowhunt.models.product_branding_response import ProductBrandingResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ProductBrandingResponse from a JSON string
product_branding_response_instance = ProductBrandingResponse.from_json(json)
# print the JSON string representation of the object
print(ProductBrandingResponse.to_json())

# convert the object into a dict
product_branding_response_dict = product_branding_response_instance.to_dict()
# create an instance of ProductBrandingResponse from a dict
product_branding_response_from_dict = ProductBrandingResponse.from_dict(product_branding_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


