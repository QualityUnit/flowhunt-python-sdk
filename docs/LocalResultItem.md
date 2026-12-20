# LocalResultItem

One AI answer Desktop checked in the user's browser.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** | Tracked prompt id; omit to match by prompt text. | [optional] 
**prompt** | **str** | Prompt text. | 
**engine** | [**LocalResultEngine**](LocalResultEngine.md) | Engine that answered. | 
**country** | **str** | ISO alpha-2 country the check ran from. | 
**checked_at** | **datetime** | When the check ran; a naive value is read as UTC. | 
**status** | [**LocalResultStatus**](LocalResultStatus.md) | How the check ended. | 
**reason** | **str** | Why the check did not return an answer. | [optional] 
**answer** | **str** | Answer text. Required when status is answered; an empty string means the engine showed no answer (Google showed no overview). | [optional] 
**sources** | [**List[LocalResultSource]**](LocalResultSource.md) | Links the answer cited. | [optional] 
**fan_out_queries** | **List[str]** | Search queries observed for this engine&#39;s answer. | [optional] 
**organic_results** | [**List[LocalResultSource]**](LocalResultSource.md) | Google&#39;s organic results on the same page; only meaningful for google_ai_overview. | [optional] 
**brand** | [**LocalResultBrandMention**](LocalResultBrandMention.md) |  | [optional] 
**domain** | [**LocalResultDomainMention**](LocalResultDomainMention.md) |  | [optional] 
**competitors** | [**List[LocalResultCompetitorMention]**](LocalResultCompetitorMention.md) | Competitors the answer names. | [optional] 

## Example

```python
from flowhunt.models.local_result_item import LocalResultItem

# TODO update the JSON string below
json = "{}"
# create an instance of LocalResultItem from a JSON string
local_result_item_instance = LocalResultItem.from_json(json)
# print the JSON string representation of the object
print(LocalResultItem.to_json())

# convert the object into a dict
local_result_item_dict = local_result_item_instance.to_dict()
# create an instance of LocalResultItem from a dict
local_result_item_from_dict = LocalResultItem.from_dict(local_result_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


