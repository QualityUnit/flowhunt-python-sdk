# GooglePPCGraphNodeResponse

One keyword or search term drawn on the graph.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**label** | **str** |  | 
**kind** | **str** |  | 
**cost_micros** | **int** |  | 
**campaign_name** | **str** |  | 
**intent** | **str** |  | [optional] 
**intent_confidence** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.google_ppc_graph_node_response import GooglePPCGraphNodeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GooglePPCGraphNodeResponse from a JSON string
google_ppc_graph_node_response_instance = GooglePPCGraphNodeResponse.from_json(json)
# print the JSON string representation of the object
print(GooglePPCGraphNodeResponse.to_json())

# convert the object into a dict
google_ppc_graph_node_response_dict = google_ppc_graph_node_response_instance.to_dict()
# create an instance of GooglePPCGraphNodeResponse from a dict
google_ppc_graph_node_response_from_dict = GooglePPCGraphNodeResponse.from_dict(google_ppc_graph_node_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


