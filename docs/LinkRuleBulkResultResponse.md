# LinkRuleBulkResultResponse

How many rules a mass action from the rules table changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 

## Example

```python
from flowhunt.models.link_rule_bulk_result_response import LinkRuleBulkResultResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkRuleBulkResultResponse from a JSON string
link_rule_bulk_result_response_instance = LinkRuleBulkResultResponse.from_json(json)
# print the JSON string representation of the object
print(LinkRuleBulkResultResponse.to_json())

# convert the object into a dict
link_rule_bulk_result_response_dict = link_rule_bulk_result_response_instance.to_dict()
# create an instance of LinkRuleBulkResultResponse from a dict
link_rule_bulk_result_response_from_dict = LinkRuleBulkResultResponse.from_dict(link_rule_bulk_result_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


