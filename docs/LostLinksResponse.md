# LostLinksResponse

Lost and downgraded monitored links, most traffic first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**links** | [**List[LostLinkSchema]**](LostLinkSchema.md) |  | 

## Example

```python
from flowhunt.models.lost_links_response import LostLinksResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LostLinksResponse from a JSON string
lost_links_response_instance = LostLinksResponse.from_json(json)
# print the JSON string representation of the object
print(LostLinksResponse.to_json())

# convert the object into a dict
lost_links_response_dict = lost_links_response_instance.to_dict()
# create an instance of LostLinksResponse from a dict
lost_links_response_from_dict = LostLinksResponse.from_dict(lost_links_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


