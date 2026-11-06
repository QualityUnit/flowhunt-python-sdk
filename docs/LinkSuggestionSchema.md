# LinkSuggestionSchema

One (page, rule) pair the generate stage found and the apply stage may write.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**suggestion_id** | **str** |  | 
**domain_id** | **str** |  | 
**rule_id** | **str** |  | 
**rule_keyword** | **str** |  | [optional] 
**destination_url** | **str** |  | [optional] 
**source_url** | **str** |  | 
**resource_type** | **str** |  | [optional] 
**occurrences** | **int** |  | 
**anchor_text** | **str** |  | [optional] 
**enabled** | **bool** |  | 
**applied_at** | **datetime** |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.link_suggestion_schema import LinkSuggestionSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkSuggestionSchema from a JSON string
link_suggestion_schema_instance = LinkSuggestionSchema.from_json(json)
# print the JSON string representation of the object
print(LinkSuggestionSchema.to_json())

# convert the object into a dict
link_suggestion_schema_dict = link_suggestion_schema_instance.to_dict()
# create an instance of LinkSuggestionSchema from a dict
link_suggestion_schema_from_dict = LinkSuggestionSchema.from_dict(link_suggestion_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


