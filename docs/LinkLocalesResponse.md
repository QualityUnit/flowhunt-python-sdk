# LinkLocalesResponse

The connected shop's locales the rule editor offers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**locales** | [**List[ShopLocaleSchema]**](ShopLocaleSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.link_locales_response import LinkLocalesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkLocalesResponse from a JSON string
link_locales_response_instance = LinkLocalesResponse.from_json(json)
# print the JSON string representation of the object
print(LinkLocalesResponse.to_json())

# convert the object into a dict
link_locales_response_dict = link_locales_response_instance.to_dict()
# create an instance of LinkLocalesResponse from a dict
link_locales_response_from_dict = LinkLocalesResponse.from_dict(link_locales_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


