# ContentScoreTargetsSchema

Writing targets for the page's type, from the on-page signal study.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page_type** | **str** |  | [optional] 
**results_page_type** | **str** |  | [optional] 
**do** | **List[str]** |  | [optional] [default to []]
**avoid** | **List[str]** |  | [optional] [default to []]

## Example

```python
from flowhunt.models.content_score_targets_schema import ContentScoreTargetsSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ContentScoreTargetsSchema from a JSON string
content_score_targets_schema_instance = ContentScoreTargetsSchema.from_json(json)
# print the JSON string representation of the object
print(ContentScoreTargetsSchema.to_json())

# convert the object into a dict
content_score_targets_schema_dict = content_score_targets_schema_instance.to_dict()
# create an instance of ContentScoreTargetsSchema from a dict
content_score_targets_schema_from_dict = ContentScoreTargetsSchema.from_dict(content_score_targets_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


