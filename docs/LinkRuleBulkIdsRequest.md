# LinkRuleBulkIdsRequest

Rule ids a mass action applies to, or a filter meaning every rule it matches. Exactly one of the two must be given.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_ids** | **List[str]** |  | [optional] 
**filter** | [**LinkRuleBulkFilter**](LinkRuleBulkFilter.md) |  | [optional] 

## Example

```python
from flowhunt.models.link_rule_bulk_ids_request import LinkRuleBulkIdsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LinkRuleBulkIdsRequest from a JSON string
link_rule_bulk_ids_request_instance = LinkRuleBulkIdsRequest.from_json(json)
# print the JSON string representation of the object
print(LinkRuleBulkIdsRequest.to_json())

# convert the object into a dict
link_rule_bulk_ids_request_dict = link_rule_bulk_ids_request_instance.to_dict()
# create an instance of LinkRuleBulkIdsRequest from a dict
link_rule_bulk_ids_request_from_dict = LinkRuleBulkIdsRequest.from_dict(link_rule_bulk_ids_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


