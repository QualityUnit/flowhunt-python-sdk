# ContentBriefSpecRowSchema

One measurable page trait against the top three's median.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | 
**yours** | **float** |  | 
**top3_median** | **float** |  | [optional] 
**credited** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.content_brief_spec_row_schema import ContentBriefSpecRowSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentBriefSpecRowSchema from a JSON string
content_brief_spec_row_schema_instance = ContentBriefSpecRowSchema.from_json(json)
# print the JSON string representation of the object
print(ContentBriefSpecRowSchema.to_json())

# convert the object into a dict
content_brief_spec_row_schema_dict = content_brief_spec_row_schema_instance.to_dict()
# create an instance of ContentBriefSpecRowSchema from a dict
content_brief_spec_row_schema_from_dict = ContentBriefSpecRowSchema.from_dict(content_brief_spec_row_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


