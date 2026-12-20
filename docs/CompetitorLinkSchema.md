# CompetitorLinkSchema

One backlink of the competitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url_from** | **str** |  | 
**domain_from** | **str** |  | 
**title** | **str** |  | [optional] 
**url_to** | **str** |  | 
**anchor** | **str** |  | [optional] 
**link_type** | **str** |  | 
**alt** | **str** |  | [optional] 
**placement** | **str** |  | [optional] 
**dofollow** | **bool** |  | [optional] [default to True]
**first_seen** | **str** | ISO date | [optional] 
**rank** | **int** | DataForSEO rank, 0-1000 | [optional] 
**change** | **str** | Change since the previous lookup | [optional] 

## Example

```python
from flowhunt.models.competitor_link_schema import CompetitorLinkSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorLinkSchema from a JSON string
competitor_link_schema_instance = CompetitorLinkSchema.from_json(json)
# print the JSON string representation of the object
print(CompetitorLinkSchema.to_json())

# convert the object into a dict
competitor_link_schema_dict = competitor_link_schema_instance.to_dict()
# create an instance of CompetitorLinkSchema from a dict
competitor_link_schema_from_dict = CompetitorLinkSchema.from_dict(competitor_link_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


