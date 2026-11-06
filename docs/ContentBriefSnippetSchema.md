# ContentBriefSnippetSchema

Title, h1 and meta description with their lengths.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rank** | **int** |  | [optional] 
**url** | **str** |  | [optional] 
**title** | **str** |  | [optional] [default to '']
**title_length** | **int** |  | [optional] [default to 0]
**h1** | **str** |  | [optional] [default to '']
**description** | **str** |  | [optional] [default to '']
**description_length** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.content_brief_snippet_schema import ContentBriefSnippetSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentBriefSnippetSchema from a JSON string
content_brief_snippet_schema_instance = ContentBriefSnippetSchema.from_json(json)
# print the JSON string representation of the object
print(ContentBriefSnippetSchema.to_json())

# convert the object into a dict
content_brief_snippet_schema_dict = content_brief_snippet_schema_instance.to_dict()
# create an instance of ContentBriefSnippetSchema from a dict
content_brief_snippet_schema_from_dict = ContentBriefSnippetSchema.from_dict(content_brief_snippet_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


