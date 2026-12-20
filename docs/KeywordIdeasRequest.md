# KeywordIdeasRequest

Seeds and filters for one page of keyword ideas.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**country** | **str** | ISO 3166-1 alpha-2 country code. | 
**language** | **str** | ISO 639-1 language code. | 
**network** | [**PlannerNetwork**](PlannerNetwork.md) |  | [optional] 
**refresh** | **bool** | Bypass the cached answer and ask Google again. | [optional] [default to False]
**keywords** | **List[str]** |  | [optional] 
**url** | **str** | Landing page Google reads for seed ideas. | [optional] 
**page_token** | **str** |  | [optional] 
**exclude_terms** | **List[str]** |  | [optional] 
**exclude_noise** | **bool** | Drop job, login and support-number interpretations. | [optional] [default to True]
**intents** | **List[str]** |  | [optional] 
**sort** | [**IdeaSort**](IdeaSort.md) |  | [optional] 

## Example

```python
from flowhunt.models.keyword_ideas_request import KeywordIdeasRequest

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordIdeasRequest from a JSON string
keyword_ideas_request_instance = KeywordIdeasRequest.from_json(json)
# print the JSON string representation of the object
print(KeywordIdeasRequest.to_json())

# convert the object into a dict
keyword_ideas_request_dict = keyword_ideas_request_instance.to_dict()
# create an instance of KeywordIdeasRequest from a dict
keyword_ideas_request_from_dict = KeywordIdeasRequest.from_dict(keyword_ideas_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


