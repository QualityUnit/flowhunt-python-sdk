# LinkPreviewMatchSchema

One rule that would link the previewed page, and what it would write.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_id** | **str** |  | 
**rule_keyword** | **str** |  | 
**destination_url** | **str** |  | 
**occurrences** | **int** |  | 
**anchor_text** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.link_preview_match_schema import LinkPreviewMatchSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkPreviewMatchSchema from a JSON string
link_preview_match_schema_instance = LinkPreviewMatchSchema.from_json(json)
# print the JSON string representation of the object
print(LinkPreviewMatchSchema.to_json())

# convert the object into a dict
link_preview_match_schema_dict = link_preview_match_schema_instance.to_dict()
# create an instance of LinkPreviewMatchSchema from a dict
link_preview_match_schema_from_dict = LinkPreviewMatchSchema.from_dict(link_preview_match_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


