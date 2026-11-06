# AmICitedAnswerFeatureElement

One bounded, non-executable preview of an answer widget.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** |  | 
**vendor_type** | **str** |  | 
**source** | **str** |  | 
**path** | **str** |  | 
**title** | **str** |  | [optional] 
**text** | **str** |  | [optional] 
**url** | **str** |  | [optional] 
**product_id** | **str** |  | [optional] 
**offer_id** | **str** |  | [optional] 
**image_url** | **str** |  | [optional] 
**table** | [**AmICitedAnswerFeatureTable**](AmICitedAnswerFeatureTable.md) |  | [optional] 
**visibility** | **str** |  | [optional] [default to 'unknown']
**metadata** | **Dict[str, object]** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_answer_feature_element import AmICitedAnswerFeatureElement

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAnswerFeatureElement from a JSON string
am_i_cited_answer_feature_element_instance = AmICitedAnswerFeatureElement.from_json(json)
# print the JSON string representation of the object
print(AmICitedAnswerFeatureElement.to_json())

# convert the object into a dict
am_i_cited_answer_feature_element_dict = am_i_cited_answer_feature_element_instance.to_dict()
# create an instance of AmICitedAnswerFeatureElement from a dict
am_i_cited_answer_feature_element_from_dict = AmICitedAnswerFeatureElement.from_dict(am_i_cited_answer_feature_element_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


