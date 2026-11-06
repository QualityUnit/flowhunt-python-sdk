# AmICitedAnswerFeatures

Answer widgets captured for one run.  Missing from ``serp_features`` means the run predates capture or used an unsupported provider. The capture status distinguishes a completed empty result from incomplete coverage with no detected elements.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schema_version** | **int** |  | [optional] [default to 1]
**capture_status** | **str** |  | 
**html_status** | **str** |  | 
**html_archive_id** | **str** |  | [optional] 
**elements** | [**List[AmICitedAnswerFeatureElement]**](AmICitedAnswerFeatureElement.md) |  | [optional] 
**counts** | **Dict[str, int]** |  | [optional] 
**truncated** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_answer_features import AmICitedAnswerFeatures

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAnswerFeatures from a JSON string
am_i_cited_answer_features_instance = AmICitedAnswerFeatures.from_json(json)
# print the JSON string representation of the object
print(AmICitedAnswerFeatures.to_json())

# convert the object into a dict
am_i_cited_answer_features_dict = am_i_cited_answer_features_instance.to_dict()
# create an instance of AmICitedAnswerFeatures from a dict
am_i_cited_answer_features_from_dict = AmICitedAnswerFeatures.from_dict(am_i_cited_answer_features_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


