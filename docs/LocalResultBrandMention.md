# LocalResultBrandMention

Whether the tracked brand is named in the answer.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mentioned** | **bool** | The brand is named in the answer. | [optional] [default to False]
**position** | **int** | Rank of the brand among all brands the answer names, 1 &#x3D; first. Omit when not mentioned. | [optional] 

## Example

```python
from flowhunt.models.local_result_brand_mention import LocalResultBrandMention

# TODO update the JSON string below
json = "{}"
# create an instance of LocalResultBrandMention from a JSON string
local_result_brand_mention_instance = LocalResultBrandMention.from_json(json)
# print the JSON string representation of the object
print(LocalResultBrandMention.to_json())

# convert the object into a dict
local_result_brand_mention_dict = local_result_brand_mention_instance.to_dict()
# create an instance of LocalResultBrandMention from a dict
local_result_brand_mention_from_dict = LocalResultBrandMention.from_dict(local_result_brand_mention_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


