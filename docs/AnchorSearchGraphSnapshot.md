# AnchorSearchGraphSnapshot

Site-audit graph version and its link-count accuracy.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**scan_date** | **date** |  | 
**observed_at** | **str** |  | 
**link_state** | **str** |  | [optional] [default to 'latest_run_observations']
**accuracy** | **str** |  | 
**urls_fetched** | **int** |  | 
**urls_planned** | **int** |  | 

## Example

```python
from flowhunt.models.anchor_search_graph_snapshot import AnchorSearchGraphSnapshot

# TODO update the JSON string below
json = "{}"
# create an instance of AnchorSearchGraphSnapshot from a JSON string
anchor_search_graph_snapshot_instance = AnchorSearchGraphSnapshot.from_json(json)
# print the JSON string representation of the object
print(AnchorSearchGraphSnapshot.to_json())

# convert the object into a dict
anchor_search_graph_snapshot_dict = anchor_search_graph_snapshot_instance.to_dict()
# create an instance of AnchorSearchGraphSnapshot from a dict
anchor_search_graph_snapshot_from_dict = AnchorSearchGraphSnapshot.from_dict(anchor_search_graph_snapshot_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


