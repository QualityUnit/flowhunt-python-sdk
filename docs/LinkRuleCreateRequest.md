# LinkRuleCreateRequest

Payload for one keyword-to-URL rule.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **str** |  | 
**destination_url** | **str** |  | 
**priority** | **int** |  | [optional] 
**locale** | **str** |  | [optional] 
**url_pattern** | **str** | Optional regular expression; when set, this rule only links on pages whose full URL matches it (e.g. &#39;/blog/&#39;). Empty means every page. | [optional] 
**case_sensitive** | **bool** |  | [optional] [default to False]
**tag_id** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.link_rule_create_request import LinkRuleCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LinkRuleCreateRequest from a JSON string
link_rule_create_request_instance = LinkRuleCreateRequest.from_json(json)
# print the JSON string representation of the object
print(LinkRuleCreateRequest.to_json())

# convert the object into a dict
link_rule_create_request_dict = link_rule_create_request_instance.to_dict()
# create an instance of LinkRuleCreateRequest from a dict
link_rule_create_request_from_dict = LinkRuleCreateRequest.from_dict(link_rule_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


