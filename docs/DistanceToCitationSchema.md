# DistanceToCitationSchema

The target URL's prompt alignment versus the cited band.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_similarity** | **float** |  | 
**cited_min** | **float** |  | 
**cited_median** | **float** |  | 
**cited_max** | **float** |  | 
**floor** | **float** |  | 
**below_floor** | **bool** |  | 

## Example

```python
from flowhunt.models.distance_to_citation_schema import DistanceToCitationSchema

# TODO update the JSON string below
json = "{}"
# create an instance of DistanceToCitationSchema from a JSON string
distance_to_citation_schema_instance = DistanceToCitationSchema.from_json(json)
# print the JSON string representation of the object
print(DistanceToCitationSchema.to_json())

# convert the object into a dict
distance_to_citation_schema_dict = distance_to_citation_schema_instance.to_dict()
# create an instance of DistanceToCitationSchema from a dict
distance_to_citation_schema_from_dict = DistanceToCitationSchema.from_dict(distance_to_citation_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


