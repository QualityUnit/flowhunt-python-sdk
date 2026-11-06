# NearestRivalSchema

The cited page most similar to the target URL.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**centroid_similarity** | **float** |  | 
**prompt_similarity_delta** | **float** |  | 

## Example

```python
from flowhunt.models.nearest_rival_schema import NearestRivalSchema

# TODO update the JSON string below
json = "{}"
# create an instance of NearestRivalSchema from a JSON string
nearest_rival_schema_instance = NearestRivalSchema.from_json(json)
# print the JSON string representation of the object
print(NearestRivalSchema.to_json())

# convert the object into a dict
nearest_rival_schema_dict = nearest_rival_schema_instance.to_dict()
# create an instance of NearestRivalSchema from a dict
nearest_rival_schema_from_dict = NearestRivalSchema.from_dict(nearest_rival_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


