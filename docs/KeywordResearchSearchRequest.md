# KeywordResearchSearchRequest

Seed keywords to find related keywords for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**country** | **str** | ISO 3166-1 alpha-2 country code. | 
**language** | **str** | ISO 639-1 language code. | 
**keywords** | **List[str]** |  | 

## Example

```python
from flowhunt.models.keyword_research_search_request import KeywordResearchSearchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordResearchSearchRequest from a JSON string
keyword_research_search_request_instance = KeywordResearchSearchRequest.from_json(json)
# print the JSON string representation of the object
print(KeywordResearchSearchRequest.to_json())

# convert the object into a dict
keyword_research_search_request_dict = keyword_research_search_request_instance.to_dict()
# create an instance of KeywordResearchSearchRequest from a dict
keyword_research_search_request_from_dict = KeywordResearchSearchRequest.from_dict(keyword_research_search_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


