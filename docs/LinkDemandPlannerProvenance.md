# LinkDemandPlannerProvenance

Market and fetch time of the additive Planner demand estimate.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country** | **str** |  | 
**language** | **str** |  | 
**fetched_at** | **str** |  | 
**source** | **str** |  | 

## Example

```python
from flowhunt.models.link_demand_planner_provenance import LinkDemandPlannerProvenance

# TODO update the JSON string below
json = "{}"
# create an instance of LinkDemandPlannerProvenance from a JSON string
link_demand_planner_provenance_instance = LinkDemandPlannerProvenance.from_json(json)
# print the JSON string representation of the object
print(LinkDemandPlannerProvenance.to_json())

# convert the object into a dict
link_demand_planner_provenance_dict = link_demand_planner_provenance_instance.to_dict()
# create an instance of LinkDemandPlannerProvenance from a dict
link_demand_planner_provenance_from_dict = LinkDemandPlannerProvenance.from_dict(link_demand_planner_provenance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


