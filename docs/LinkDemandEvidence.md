# LinkDemandEvidence

Explain why a snapshot candidate ranked and where it points.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | **str** |  | 
**keyword** | **str** |  | 
**since** | **date** |  | [optional] 
**until** | **date** |  | [optional] 
**clicks** | **int** |  | [optional] 
**impressions** | **int** |  | [optional] 
**conversions** | **float** |  | [optional] 
**search_volume** | **int** |  | [optional] 
**planner** | [**LinkDemandPlannerProvenance**](LinkDemandPlannerProvenance.md) |  | [optional] 
**incoming_links** | **int** |  | [optional] 
**match_type** | **str** |  | 
**destination_confidence** | **str** |  | 
**stale_metrics** | **bool** |  | [optional] [default to False]
**explanation** | **str** |  | 

## Example

```python
from flowhunt.models.link_demand_evidence import LinkDemandEvidence

# TODO update the JSON string below
json = "{}"
# create an instance of LinkDemandEvidence from a JSON string
link_demand_evidence_instance = LinkDemandEvidence.from_json(json)
# print the JSON string representation of the object
print(LinkDemandEvidence.to_json())

# convert the object into a dict
link_demand_evidence_dict = link_demand_evidence_instance.to_dict()
# create an instance of LinkDemandEvidence from a dict
link_demand_evidence_from_dict = LinkDemandEvidence.from_dict(link_demand_evidence_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


