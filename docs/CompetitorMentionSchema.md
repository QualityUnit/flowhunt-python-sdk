# CompetitorMentionSchema

A competitor rolled up across providers, with how many named it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**url** | **str** |  | [optional] 
**mentions** | **int** |  | 

## Example

```python
from flowhunt.models.competitor_mention_schema import CompetitorMentionSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorMentionSchema from a JSON string
competitor_mention_schema_instance = CompetitorMentionSchema.from_json(json)
# print the JSON string representation of the object
print(CompetitorMentionSchema.to_json())

# convert the object into a dict
competitor_mention_schema_dict = competitor_mention_schema_instance.to_dict()
# create an instance of CompetitorMentionSchema from a dict
competitor_mention_schema_from_dict = CompetitorMentionSchema.from_dict(competitor_mention_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


