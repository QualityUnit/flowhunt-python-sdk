# LinkRuleBulkPriorityRequest

Rule ids and the priority to set on all of them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_ids** | **List[str]** |  | [optional] 
**filter** | [**LinkRuleBulkFilter**](LinkRuleBulkFilter.md) |  | [optional] 
**priority** | **int** |  | 

## Example

```python
from flowhunt.models.link_rule_bulk_priority_request import LinkRuleBulkPriorityRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LinkRuleBulkPriorityRequest from a JSON string
link_rule_bulk_priority_request_instance = LinkRuleBulkPriorityRequest.from_json(json)
# print the JSON string representation of the object
print(LinkRuleBulkPriorityRequest.to_json())

# convert the object into a dict
link_rule_bulk_priority_request_dict = link_rule_bulk_priority_request_instance.to_dict()
# create an instance of LinkRuleBulkPriorityRequest from a dict
link_rule_bulk_priority_request_from_dict = LinkRuleBulkPriorityRequest.from_dict(link_rule_bulk_priority_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


