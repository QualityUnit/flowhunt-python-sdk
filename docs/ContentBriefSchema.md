# ContentBriefSchema

What the ranking pages write that the page does not.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**terms** | [**List[ContentBriefTermSchema]**](ContentBriefTermSchema.md) |  | [optional] [default to []]
**missing_sections** | [**List[ContentBriefSectionSchema]**](ContentBriefSectionSchema.md) |  | [optional] [default to []]
**outlines** | [**List[ContentBriefOutlineSchema]**](ContentBriefOutlineSchema.md) |  | [optional] [default to []]
**questions** | [**List[ContentBriefQuestionSchema]**](ContentBriefQuestionSchema.md) |  | [optional] [default to []]
**snippets** | [**ContentBriefSnippetsSchema**](ContentBriefSnippetsSchema.md) |  | [optional] 
**spec** | [**List[ContentBriefSpecRowSchema]**](ContentBriefSpecRowSchema.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.content_brief_schema import ContentBriefSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentBriefSchema from a JSON string
content_brief_schema_instance = ContentBriefSchema.from_json(json)
# print the JSON string representation of the object
print(ContentBriefSchema.to_json())

# convert the object into a dict
content_brief_schema_dict = content_brief_schema_instance.to_dict()
# create an instance of ContentBriefSchema from a dict
content_brief_schema_from_dict = ContentBriefSchema.from_dict(content_brief_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


