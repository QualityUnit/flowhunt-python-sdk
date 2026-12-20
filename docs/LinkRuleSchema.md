# LinkRuleSchema

One keyword-to-URL rule.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_id** | **str** |  | 
**domain_id** | **str** |  | 
**keyword** | **str** |  | 
**destination_url** | **str** |  | 
**status** | **str** |  | 
**priority** | **int** |  | 
**locale** | **str** |  | [optional] 
**url_pattern** | **str** |  | [optional] 
**case_sensitive** | **bool** |  | [optional] [default to False]
**source** | **str** |  | 
**tag_id** | **str** |  | [optional] 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 

## Example

```python
from flowhunt.models.link_rule_schema import LinkRuleSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkRuleSchema from a JSON string
link_rule_schema_instance = LinkRuleSchema.from_json(json)
# print the JSON string representation of the object
print(LinkRuleSchema.to_json())

# convert the object into a dict
link_rule_schema_dict = link_rule_schema_instance.to_dict()
# create an instance of LinkRuleSchema from a dict
link_rule_schema_from_dict = LinkRuleSchema.from_dict(link_rule_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


