# LinkImpactLinkSchema

One backlink drawn on a priority page's impact chart.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backlink_id** | **str** |  | 
**source_url** | **str** |  | 
**status** | **str** |  | 
**partner_id** | **str** |  | [optional] 
**live_on** | **date** |  | 
**lost_on** | **date** |  | [optional] 

## Example

```python
from flowhunt.models.link_impact_link_schema import LinkImpactLinkSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkImpactLinkSchema from a JSON string
link_impact_link_schema_instance = LinkImpactLinkSchema.from_json(json)
# print the JSON string representation of the object
print(LinkImpactLinkSchema.to_json())

# convert the object into a dict
link_impact_link_schema_dict = link_impact_link_schema_instance.to_dict()
# create an instance of LinkImpactLinkSchema from a dict
link_impact_link_schema_from_dict = LinkImpactLinkSchema.from_dict(link_impact_link_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


