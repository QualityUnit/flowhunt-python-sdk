# LinkTargetImpactResponse

A priority page's organic traffic and position beside its links.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_id** | **str** |  | 
**url** | **str** |  | 
**start_day** | **date** |  | 
**end_day** | **date** |  | 
**points** | [**List[LinkImpactPointSchema]**](LinkImpactPointSchema.md) |  | 
**links** | [**List[LinkImpactLinkSchema]**](LinkImpactLinkSchema.md) |  | 

## Example

```python
from flowhunt.models.link_target_impact_response import LinkTargetImpactResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkTargetImpactResponse from a JSON string
link_target_impact_response_instance = LinkTargetImpactResponse.from_json(json)
# print the JSON string representation of the object
print(LinkTargetImpactResponse.to_json())

# convert the object into a dict
link_target_impact_response_dict = link_target_impact_response_instance.to_dict()
# create an instance of LinkTargetImpactResponse from a dict
link_target_impact_response_from_dict = LinkTargetImpactResponse.from_dict(link_target_impact_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


