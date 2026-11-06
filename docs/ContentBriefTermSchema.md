# ContentBriefTermSchema

A word or phrase most ranking pages use, against the page's own use.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**term** | **str** |  | 
**forms** | **List[str]** |  | [optional] [default to []]
**kind** | **str** |  | 
**pages** | **int** |  | 
**of_pages** | **int** |  | 
**median_per_1k** | **float** |  | 
**yours_per_1k** | **float** |  | 
**status** | **str** |  | 

## Example

```python
from flowhunt.models.content_brief_term_schema import ContentBriefTermSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentBriefTermSchema from a JSON string
content_brief_term_schema_instance = ContentBriefTermSchema.from_json(json)
# print the JSON string representation of the object
print(ContentBriefTermSchema.to_json())

# convert the object into a dict
content_brief_term_schema_dict = content_brief_term_schema_instance.to_dict()
# create an instance of ContentBriefTermSchema from a dict
content_brief_term_schema_from_dict = ContentBriefTermSchema.from_dict(content_brief_term_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


