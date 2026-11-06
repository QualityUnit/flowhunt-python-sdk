# LinkRuleBulkLocaleRequest

Rule ids and the locale to set on all of them; null means any language.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_ids** | **List[str]** |  | [optional] 
**filter** | [**LinkRuleBulkFilter**](LinkRuleBulkFilter.md) |  | [optional] 
**locale** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.link_rule_bulk_locale_request import LinkRuleBulkLocaleRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LinkRuleBulkLocaleRequest from a JSON string
link_rule_bulk_locale_request_instance = LinkRuleBulkLocaleRequest.from_json(json)
# print the JSON string representation of the object
print(LinkRuleBulkLocaleRequest.to_json())

# convert the object into a dict
link_rule_bulk_locale_request_dict = link_rule_bulk_locale_request_instance.to_dict()
# create an instance of LinkRuleBulkLocaleRequest from a dict
link_rule_bulk_locale_request_from_dict = LinkRuleBulkLocaleRequest.from_dict(link_rule_bulk_locale_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


