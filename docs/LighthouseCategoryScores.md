# LighthouseCategoryScores

Lighthouse category scores on the public zero-to-100 scale.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**performance** | **float** |  | [optional] 
**accessibility** | **float** |  | [optional] 
**best_practices** | **float** |  | [optional] 
**seo** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.lighthouse_category_scores import LighthouseCategoryScores

# TODO update the JSON string below
json = "{}"
# create an instance of LighthouseCategoryScores from a JSON string
lighthouse_category_scores_instance = LighthouseCategoryScores.from_json(json)
# print the JSON string representation of the object
print(LighthouseCategoryScores.to_json())

# convert the object into a dict
lighthouse_category_scores_dict = lighthouse_category_scores_instance.to_dict()
# create an instance of LighthouseCategoryScores from a dict
lighthouse_category_scores_from_dict = LighthouseCategoryScores.from_dict(lighthouse_category_scores_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


