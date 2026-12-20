# AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema

One priority page ranked for an offered link, with why.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | [**LinkTargetSchema**](LinkTargetSchema.md) |  | 
**score** | **float** |  | 
**intent** | **float** | Topic match of the two pages, 0 to 1 | [optional] 
**need** | **float** | Share of the target still missing, 0 to 1 | 
**pacing** | **float** | 1 when the page has room this month | 
**priority_weight** | **float** |  | 
**target_reached** | **bool** |  | 
**pace_limited** | **bool** |  | 
**source_host_already_links** | **bool** |  | 

## Example

```python
from flowhunt.models.app_presentation_schemas_responses_amicited_link_exchange_link_suggestion_schema import AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema

# TODO update the JSON string below
json = "{}"
# create an instance of AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema from a JSON string
app_presentation_schemas_responses_amicited_link_exchange_link_suggestion_schema_instance = AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema.from_json(json)
# print the JSON string representation of the object
print(AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema.to_json())

# convert the object into a dict
app_presentation_schemas_responses_amicited_link_exchange_link_suggestion_schema_dict = app_presentation_schemas_responses_amicited_link_exchange_link_suggestion_schema_instance.to_dict()
# create an instance of AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema from a dict
app_presentation_schemas_responses_amicited_link_exchange_link_suggestion_schema_from_dict = AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema.from_dict(app_presentation_schemas_responses_amicited_link_exchange_link_suggestion_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


