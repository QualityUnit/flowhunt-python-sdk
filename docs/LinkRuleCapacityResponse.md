# LinkRuleCapacityResponse

A workspace's rule count against its plan cap.  ``limit`` and ``remaining`` are omitted (null) for an unlimited plan rather than sent as a negative number, so the import dialog can warn before it submits a batch instead of only after the create call is refused. ``max_keyword_words`` is not workspace-dependent -- it is the same ``MAX_KEYWORD_WORDS`` every rule is validated against -- but this is the endpoint that already answers \"what may this workspace create\", so the import dialog reads the word cap from here rather than a value hard-coded in the browser, where it would drift from the backend's own constant.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 
**limit** | **int** |  | [optional] 
**remaining** | **int** |  | [optional] 
**max_keyword_words** | **int** |  | [optional] [default to 6]

## Example

```python
from flowhunt.models.link_rule_capacity_response import LinkRuleCapacityResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkRuleCapacityResponse from a JSON string
link_rule_capacity_response_instance = LinkRuleCapacityResponse.from_json(json)
# print the JSON string representation of the object
print(LinkRuleCapacityResponse.to_json())

# convert the object into a dict
link_rule_capacity_response_dict = link_rule_capacity_response_instance.to_dict()
# create an instance of LinkRuleCapacityResponse from a dict
link_rule_capacity_response_from_dict = LinkRuleCapacityResponse.from_dict(link_rule_capacity_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


