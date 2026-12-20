# GapPageSchema

A page of a gap site with its links to the competitors.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**title** | **str** |  | [optional] 
**rank** | **int** | DataForSEO rank, 0-1000 | [optional] 
**links** | [**List[GapLinkSchema]**](GapLinkSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.gap_page_schema import GapPageSchema

# TODO update the JSON string below
json = "{}"
# create an instance of GapPageSchema from a JSON string
gap_page_schema_instance = GapPageSchema.from_json(json)
# print the JSON string representation of the object
print(GapPageSchema.to_json())

# convert the object into a dict
gap_page_schema_dict = gap_page_schema_instance.to_dict()
# create an instance of GapPageSchema from a dict
gap_page_schema_from_dict = GapPageSchema.from_dict(gap_page_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


