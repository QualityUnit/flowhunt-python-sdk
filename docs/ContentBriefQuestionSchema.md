# ContentBriefQuestionSchema

A question searchers or ranking pages ask, and whether the page answers it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**question** | **str** |  | 
**source** | **str** |  | 
**pages** | **int** |  | [optional] [default to 0]
**status** | **str** |  | 

## Example

```python
from flowhunt.models.content_brief_question_schema import ContentBriefQuestionSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentBriefQuestionSchema from a JSON string
content_brief_question_schema_instance = ContentBriefQuestionSchema.from_json(json)
# print the JSON string representation of the object
print(ContentBriefQuestionSchema.to_json())

# convert the object into a dict
content_brief_question_schema_dict = content_brief_question_schema_instance.to_dict()
# create an instance of ContentBriefQuestionSchema from a dict
content_brief_question_schema_from_dict = ContentBriefQuestionSchema.from_dict(content_brief_question_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


