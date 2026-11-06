# LinkRuleBulkStatusRequest

Rule ids and the status to set on all of them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_ids** | **List[str]** |  | [optional] 
**filter** | [**LinkRuleBulkFilter**](LinkRuleBulkFilter.md) |  | [optional] 
**status** | [**LinkRuleStatus**](LinkRuleStatus.md) |  | 

## Example

```python
from flowhunt.models.link_rule_bulk_status_request import LinkRuleBulkStatusRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LinkRuleBulkStatusRequest from a JSON string
link_rule_bulk_status_request_instance = LinkRuleBulkStatusRequest.from_json(json)
# print the JSON string representation of the object
print(LinkRuleBulkStatusRequest.to_json())

# convert the object into a dict
link_rule_bulk_status_request_dict = link_rule_bulk_status_request_instance.to_dict()
# create an instance of LinkRuleBulkStatusRequest from a dict
link_rule_bulk_status_request_from_dict = LinkRuleBulkStatusRequest.from_dict(link_rule_bulk_status_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


