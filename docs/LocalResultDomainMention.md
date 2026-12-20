# LocalResultDomainMention

Whether the tracked domain appears in the answer text.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mentioned** | **bool** | The tracked domain&#39;s hostname appears in the answer text. | [optional] [default to False]

## Example

```python
from flowhunt.models.local_result_domain_mention import LocalResultDomainMention

# TODO update the JSON string below
json = "{}"
# create an instance of LocalResultDomainMention from a JSON string
local_result_domain_mention_instance = LocalResultDomainMention.from_json(json)
# print the JSON string representation of the object
print(LocalResultDomainMention.to_json())

# convert the object into a dict
local_result_domain_mention_dict = local_result_domain_mention_instance.to_dict()
# create an instance of LocalResultDomainMention from a dict
local_result_domain_mention_from_dict = LocalResultDomainMention.from_dict(local_result_domain_mention_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


