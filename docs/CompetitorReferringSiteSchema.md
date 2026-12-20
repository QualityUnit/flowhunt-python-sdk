# CompetitorReferringSiteSchema

A site linking to the competitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** |  | 
**backlinks** | **int** |  | 
**rank** | **int** | DataForSEO rank, 0-1000 | [optional] 
**spam_score** | **int** |  | [optional] 
**first_seen** | **str** | ISO date | [optional] 
**links_to_us** | **bool** | The site links to the domain too | 
**change** | **str** | Change since the previous lookup | [optional] 
**partner** | [**PartnerRefSchema**](PartnerRefSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.competitor_referring_site_schema import CompetitorReferringSiteSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorReferringSiteSchema from a JSON string
competitor_referring_site_schema_instance = CompetitorReferringSiteSchema.from_json(json)
# print the JSON string representation of the object
print(CompetitorReferringSiteSchema.to_json())

# convert the object into a dict
competitor_referring_site_schema_dict = competitor_referring_site_schema_instance.to_dict()
# create an instance of CompetitorReferringSiteSchema from a dict
competitor_referring_site_schema_from_dict = CompetitorReferringSiteSchema.from_dict(competitor_referring_site_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


