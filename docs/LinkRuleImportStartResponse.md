# LinkRuleImportStartResponse

Acknowledges an accepted import; the rows are inserted in the background.  Insertion runs in a Celery task, so no per-row created/failed list comes back here. The task logs a created/failed summary and skips bad rows.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_rows** | **int** |  | [optional] [default to 0]
**message** | **str** |  | [optional] [default to '']

## Example

```python
from flowhunt.models.link_rule_import_start_response import LinkRuleImportStartResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkRuleImportStartResponse from a JSON string
link_rule_import_start_response_instance = LinkRuleImportStartResponse.from_json(json)
# print the JSON string representation of the object
print(LinkRuleImportStartResponse.to_json())

# convert the object into a dict
link_rule_import_start_response_dict = link_rule_import_start_response_instance.to_dict()
# create an instance of LinkRuleImportStartResponse from a dict
link_rule_import_start_response_from_dict = LinkRuleImportStartResponse.from_dict(link_rule_import_start_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


