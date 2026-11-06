# ContentBriefSnippetsSchema

The page's snippet beside the top three's.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**yours** | [**ContentBriefSnippetSchema**](ContentBriefSnippetSchema.md) |  | 
**top** | [**List[ContentBriefSnippetSchema]**](ContentBriefSnippetSchema.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.content_brief_snippets_schema import ContentBriefSnippetsSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentBriefSnippetsSchema from a JSON string
content_brief_snippets_schema_instance = ContentBriefSnippetsSchema.from_json(json)
# print the JSON string representation of the object
print(ContentBriefSnippetsSchema.to_json())

# convert the object into a dict
content_brief_snippets_schema_dict = content_brief_snippets_schema_instance.to_dict()
# create an instance of ContentBriefSnippetsSchema from a dict
content_brief_snippets_schema_from_dict = ContentBriefSnippetsSchema.from_dict(content_brief_snippets_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


