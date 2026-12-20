# LinkImpactPointSchema

One day of a priority page's traffic and live links.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **date** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**average_position** | **float** |  | [optional] 
**active_links** | **int** |  | 

## Example

```python
from flowhunt.models.link_impact_point_schema import LinkImpactPointSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkImpactPointSchema from a JSON string
link_impact_point_schema_instance = LinkImpactPointSchema.from_json(json)
# print the JSON string representation of the object
print(LinkImpactPointSchema.to_json())

# convert the object into a dict
link_impact_point_schema_dict = link_impact_point_schema_instance.to_dict()
# create an instance of LinkImpactPointSchema from a dict
link_impact_point_schema_from_dict = LinkImpactPointSchema.from_dict(link_impact_point_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


