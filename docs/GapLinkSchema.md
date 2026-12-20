# GapLinkSchema

One link from a gap site's page to a competitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**competitor** | **str** |  | 
**url_to** | **str** |  | 
**anchor** | **str** |  | [optional] 
**dofollow** | **bool** |  | [optional] [default to True]
**first_seen** | **str** | ISO date | [optional] 

## Example

```python
from flowhunt.models.gap_link_schema import GapLinkSchema

# TODO update the JSON string below
json = "{}"
# create an instance of GapLinkSchema from a JSON string
gap_link_schema_instance = GapLinkSchema.from_json(json)
# print the JSON string representation of the object
print(GapLinkSchema.to_json())

# convert the object into a dict
gap_link_schema_dict = gap_link_schema_instance.to_dict()
# create an instance of GapLinkSchema from a dict
gap_link_schema_from_dict = GapLinkSchema.from_dict(gap_link_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


