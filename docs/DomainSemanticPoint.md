# DomainSemanticPoint

One plotted point in the domain-wide semantic map payload.  A single flat shape covers all three point types; fields that don't apply to a given ``type`` stay ``None`` (``host``/``you`` only appear on ``title`` points, ``rank``/``meta`` only on ``prompt`` points, ``promptId`` on both ``prompt`` and ``query`` points).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**type** | [**DomainSemanticPointType**](DomainSemanticPointType.md) |  | 
**x** | **float** |  | 
**y** | **float** |  | 
**cluster** | **str** |  | [optional] 
**label** | **str** |  | 
**prompt_id** | **str** |  | [optional] 
**rank** | **int** |  | [optional] 
**meta** | **str** |  | [optional] 
**host** | **str** |  | [optional] 
**you** | **bool** |  | [optional] 

## Example

```python
from flowhunt.models.domain_semantic_point import DomainSemanticPoint

# TODO update the JSON string below
json = "{}"
# create an instance of DomainSemanticPoint from a JSON string
domain_semantic_point_instance = DomainSemanticPoint.from_json(json)
# print the JSON string representation of the object
print(DomainSemanticPoint.to_json())

# convert the object into a dict
domain_semantic_point_dict = domain_semantic_point_instance.to_dict()
# create an instance of DomainSemanticPoint from a dict
domain_semantic_point_from_dict = DomainSemanticPoint.from_dict(domain_semantic_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


