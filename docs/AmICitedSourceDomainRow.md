# AmICitedSourceDomainRow

One domain's row in the sources metrics table.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**is_you** | **bool** |  | 
**source_type** | [**SourceType**](SourceType.md) |  | 
**citations** | **int** |  | 
**urls** | **int** |  | 
**share** | **float** |  | 
**delta** | **float** |  | [optional] 
**prev_citations** | **int** |  | [optional] 
**engines** | [**List[AmICitedPromptEngine]**](AmICitedPromptEngine.md) |  | 
**by_provider** | **Dict[str, int]** |  | 
**trend** | **List[int]** |  | 
**web_vitals** | [**AmICitedSourceWebVitals**](AmICitedSourceWebVitals.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_source_domain_row import AmICitedSourceDomainRow

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSourceDomainRow from a JSON string
am_i_cited_source_domain_row_instance = AmICitedSourceDomainRow.from_json(json)
# print the JSON string representation of the object
print(AmICitedSourceDomainRow.to_json())

# convert the object into a dict
am_i_cited_source_domain_row_dict = am_i_cited_source_domain_row_instance.to_dict()
# create an instance of AmICitedSourceDomainRow from a dict
am_i_cited_source_domain_row_from_dict = AmICitedSourceDomainRow.from_dict(am_i_cited_source_domain_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


