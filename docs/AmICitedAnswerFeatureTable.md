# AmICitedAnswerFeatureTable

A small table preview extracted from an answer widget.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**header** | **List[str]** |  | [optional] 
**rows** | **List[List[str]]** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_answer_feature_table import AmICitedAnswerFeatureTable

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAnswerFeatureTable from a JSON string
am_i_cited_answer_feature_table_instance = AmICitedAnswerFeatureTable.from_json(json)
# print the JSON string representation of the object
print(AmICitedAnswerFeatureTable.to_json())

# convert the object into a dict
am_i_cited_answer_feature_table_dict = am_i_cited_answer_feature_table_instance.to_dict()
# create an instance of AmICitedAnswerFeatureTable from a dict
am_i_cited_answer_feature_table_from_dict = AmICitedAnswerFeatureTable.from_dict(am_i_cited_answer_feature_table_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


