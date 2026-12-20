# LinkAiCitationsSchema

How often AI answers to this domain's prompts cited the page and its site.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**window_days** | **int** |  | 
**page** | **int** | Citations of the offered page | 
**site** | **int** | Citations of any page on the offering site | 
**prompts** | **int** | Prompts whose answers cited the site | 
**engines** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.link_ai_citations_schema import LinkAiCitationsSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkAiCitationsSchema from a JSON string
link_ai_citations_schema_instance = LinkAiCitationsSchema.from_json(json)
# print the JSON string representation of the object
print(LinkAiCitationsSchema.to_json())

# convert the object into a dict
link_ai_citations_schema_dict = link_ai_citations_schema_instance.to_dict()
# create an instance of LinkAiCitationsSchema from a dict
link_ai_citations_schema_from_dict = LinkAiCitationsSchema.from_dict(link_ai_citations_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


