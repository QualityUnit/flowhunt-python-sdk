# LinkRuleListResponse

One page of rules.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rules** | [**List[LinkRuleSchema]**](LinkRuleSchema.md) |  | [optional] 
**total** | **int** |  | [optional] [default to 0]
**page** | **int** |  | [optional] [default to 1]
**page_size** | **int** |  | [optional] [default to 50]

## Example

```python
from flowhunt.models.link_rule_list_response import LinkRuleListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkRuleListResponse from a JSON string
link_rule_list_response_instance = LinkRuleListResponse.from_json(json)
# print the JSON string representation of the object
print(LinkRuleListResponse.to_json())

# convert the object into a dict
link_rule_list_response_dict = link_rule_list_response_instance.to_dict()
# create an instance of LinkRuleListResponse from a dict
link_rule_list_response_from_dict = LinkRuleListResponse.from_dict(link_rule_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


