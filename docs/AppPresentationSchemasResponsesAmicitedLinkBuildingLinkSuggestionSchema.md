# AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema

One (page, rule) pair the generate stage found and the apply stage may write.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**suggestion_id** | **str** |  | 
**domain_id** | **str** |  | 
**rule_id** | **str** |  | [optional] 
**candidate_key** | **str** |  | [optional] 
**snapshot_id** | **str** |  | [optional] 
**content_status** | **str** |  | [optional] [default to 'unknown']
**rule_keyword** | **str** |  | [optional] 
**destination_url** | **str** |  | [optional] 
**evidence** | [**LinkDemandEvidence**](LinkDemandEvidence.md) |  | [optional] 
**source_url** | **str** |  | 
**resource_type** | **str** |  | [optional] 
**occurrences** | **int** |  | 
**anchor_text** | **str** |  | [optional] 
**enabled** | **bool** |  | 
**applied_at** | **str** |  | [optional] 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 

## Example

```python
from flowhunt.models.app_presentation_schemas_responses_amicited_link_building_link_suggestion_schema import AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema

# TODO update the JSON string below
json = "{}"
# create an instance of AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema from a JSON string
app_presentation_schemas_responses_amicited_link_building_link_suggestion_schema_instance = AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema.from_json(json)
# print the JSON string representation of the object
print(AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema.to_json())

# convert the object into a dict
app_presentation_schemas_responses_amicited_link_building_link_suggestion_schema_dict = app_presentation_schemas_responses_amicited_link_building_link_suggestion_schema_instance.to_dict()
# create an instance of AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema from a dict
app_presentation_schemas_responses_amicited_link_building_link_suggestion_schema_from_dict = AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema.from_dict(app_presentation_schemas_responses_amicited_link_building_link_suggestion_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


