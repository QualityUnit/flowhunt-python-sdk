# GSCSitemapsResponse

Live sitemap records returned by Google Search Console.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | **List[Dict[str, object]]** |  | 

## Example

```python
from flowhunt.models.gsc_sitemaps_response import GSCSitemapsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GSCSitemapsResponse from a JSON string
gsc_sitemaps_response_instance = GSCSitemapsResponse.from_json(json)
# print the JSON string representation of the object
print(GSCSitemapsResponse.to_json())

# convert the object into a dict
gsc_sitemaps_response_dict = gsc_sitemaps_response_instance.to_dict()
# create an instance of GSCSitemapsResponse from a dict
gsc_sitemaps_response_from_dict = GSCSitemapsResponse.from_dict(gsc_sitemaps_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


