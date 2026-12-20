# LinkClusterSchema

Domains that mostly link to each other (#11270).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domains** | **List[str]** |  | 
**density** | **float** | Linked pairs out of every possible pair | 
**linked_pairs** | **int** |  | 
**swaps** | **int** | Pairs that link both ways | 
**loop** | **bool** | One-way links run in a circle, a link wheel | 
**risk** | **str** |  | 

## Example

```python
from flowhunt.models.link_cluster_schema import LinkClusterSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkClusterSchema from a JSON string
link_cluster_schema_instance = LinkClusterSchema.from_json(json)
# print the JSON string representation of the object
print(LinkClusterSchema.to_json())

# convert the object into a dict
link_cluster_schema_dict = link_cluster_schema_instance.to_dict()
# create an instance of LinkClusterSchema from a dict
link_cluster_schema_from_dict = LinkClusterSchema.from_dict(link_cluster_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


