# SemanticPoint

One plotted point in the semantic map payload (2D, clustered).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**x** | **float** |  | 
**y** | **float** |  | 
**type** | [**SemanticPointType**](SemanticPointType.md) |  | 
**cluster** | **str** |  | [optional] 
**url** | **str** |  | [optional] 
**text** | **str** |  | 

## Example

```python
from flowhunt.models.semantic_point import SemanticPoint

# TODO update the JSON string below
json = "{}"
# create an instance of SemanticPoint from a JSON string
semantic_point_instance = SemanticPoint.from_json(json)
# print the JSON string representation of the object
print(SemanticPoint.to_json())

# convert the object into a dict
semantic_point_dict = semantic_point_instance.to_dict()
# create an instance of SemanticPoint from a dict
semantic_point_from_dict = SemanticPoint.from_dict(semantic_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


