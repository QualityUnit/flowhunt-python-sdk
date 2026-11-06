# ContentBriefOutlineSchema

One top page's h2 and h3 outline, as ``[level, text]`` pairs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rank** | **int** |  | [optional] 
**url** | **str** |  | 
**headings** | **List[List[str]]** |  | [optional] [default to []]

## Example

```python
from flowhunt.models.content_brief_outline_schema import ContentBriefOutlineSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentBriefOutlineSchema from a JSON string
content_brief_outline_schema_instance = ContentBriefOutlineSchema.from_json(json)
# print the JSON string representation of the object
print(ContentBriefOutlineSchema.to_json())

# convert the object into a dict
content_brief_outline_schema_dict = content_brief_outline_schema_instance.to_dict()
# create an instance of ContentBriefOutlineSchema from a dict
content_brief_outline_schema_from_dict = ContentBriefOutlineSchema.from_dict(content_brief_outline_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


