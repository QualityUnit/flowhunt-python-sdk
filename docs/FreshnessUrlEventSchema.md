# FreshnessUrlEventSchema

One URL a host added to or removed from its sitemaps.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**day** | **date** |  | 
**event** | **str** |  | 
**url** | **str** |  | 
**normalized_url** | **str** |  | 
**path** | **str** |  | 
**directory** | **str** |  | 
**lastmod** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.freshness_url_event_schema import FreshnessUrlEventSchema

# TODO update the JSON string below
json = "{}"
# create an instance of FreshnessUrlEventSchema from a JSON string
freshness_url_event_schema_instance = FreshnessUrlEventSchema.from_json(json)
# print the JSON string representation of the object
print(FreshnessUrlEventSchema.to_json())

# convert the object into a dict
freshness_url_event_schema_dict = freshness_url_event_schema_instance.to_dict()
# create an instance of FreshnessUrlEventSchema from a dict
freshness_url_event_schema_from_dict = FreshnessUrlEventSchema.from_dict(freshness_url_event_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


