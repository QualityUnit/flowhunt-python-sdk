# AmICitedSerpFeatures

What the results page a run was read from showed besides organic links.  ``item_types`` is every element type the page had, organic included. Absent (``None``) on a run means the page was not captured, not that it was plain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**item_types** | **List[str]** |  | [optional] 
**se_results_count** | **int** |  | [optional] 
**features** | [**List[AmICitedSerpFeature]**](AmICitedSerpFeature.md) |  | [optional] 
**answer_features** | [**AmICitedAnswerFeatures**](AmICitedAnswerFeatures.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_serp_features import AmICitedSerpFeatures

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSerpFeatures from a JSON string
am_i_cited_serp_features_instance = AmICitedSerpFeatures.from_json(json)
# print the JSON string representation of the object
print(AmICitedSerpFeatures.to_json())

# convert the object into a dict
am_i_cited_serp_features_dict = am_i_cited_serp_features_instance.to_dict()
# create an instance of AmICitedSerpFeatures from a dict
am_i_cited_serp_features_from_dict = AmICitedSerpFeatures.from_dict(am_i_cited_serp_features_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


