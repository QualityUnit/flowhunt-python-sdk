# ContentBriefSectionSchema

A subtopic top pages give a section that the page has no heading for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**topic** | **str** |  | 
**pages** | **int** |  | 
**of_pages** | **int** |  | 
**example_headings** | **List[str]** |  | [optional] [default to []]

## Example

```python
from flowhunt.models.content_brief_section_schema import ContentBriefSectionSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentBriefSectionSchema from a JSON string
content_brief_section_schema_instance = ContentBriefSectionSchema.from_json(json)
# print the JSON string representation of the object
print(ContentBriefSectionSchema.to_json())

# convert the object into a dict
content_brief_section_schema_dict = content_brief_section_schema_instance.to_dict()
# create an instance of ContentBriefSectionSchema from a dict
content_brief_section_schema_from_dict = ContentBriefSectionSchema.from_dict(content_brief_section_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


