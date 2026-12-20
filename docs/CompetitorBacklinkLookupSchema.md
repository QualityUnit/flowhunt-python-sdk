# CompetitorBacklinkLookupSchema

A competitor whose backlinks are stored, and when they were read.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**competitor** | **str** |  | 
**fetched_at** | **str** |  | 

## Example

```python
from flowhunt.models.competitor_backlink_lookup_schema import CompetitorBacklinkLookupSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorBacklinkLookupSchema from a JSON string
competitor_backlink_lookup_schema_instance = CompetitorBacklinkLookupSchema.from_json(json)
# print the JSON string representation of the object
print(CompetitorBacklinkLookupSchema.to_json())

# convert the object into a dict
competitor_backlink_lookup_schema_dict = competitor_backlink_lookup_schema_instance.to_dict()
# create an instance of CompetitorBacklinkLookupSchema from a dict
competitor_backlink_lookup_schema_from_dict = CompetitorBacklinkLookupSchema.from_dict(competitor_backlink_lookup_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


