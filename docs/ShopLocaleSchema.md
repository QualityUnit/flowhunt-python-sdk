# ShopLocaleSchema

One published storefront locale a rule may be scoped to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | 
**name** | **str** |  | 
**primary** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.shop_locale_schema import ShopLocaleSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ShopLocaleSchema from a JSON string
shop_locale_schema_instance = ShopLocaleSchema.from_json(json)
# print the JSON string representation of the object
print(ShopLocaleSchema.to_json())

# convert the object into a dict
shop_locale_schema_dict = shop_locale_schema_instance.to_dict()
# create an instance of ShopLocaleSchema from a dict
shop_locale_schema_from_dict = ShopLocaleSchema.from_dict(shop_locale_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


