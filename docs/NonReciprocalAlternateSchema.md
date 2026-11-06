# NonReciprocalAlternateSchema

An alternate edge whose target declares no matching edge back.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **str** |  | 
**source_url_key** | **str** |  | 
**target_url** | **str** |  | 
**target_url_key** | **str** |  | 
**hreflang** | **str** |  | 

## Example

```python
from flowhunt.models.non_reciprocal_alternate_schema import NonReciprocalAlternateSchema

# TODO update the JSON string below
json = "{}"
# create an instance of NonReciprocalAlternateSchema from a JSON string
non_reciprocal_alternate_schema_instance = NonReciprocalAlternateSchema.from_json(json)
# print the JSON string representation of the object
print(NonReciprocalAlternateSchema.to_json())

# convert the object into a dict
non_reciprocal_alternate_schema_dict = non_reciprocal_alternate_schema_instance.to_dict()
# create an instance of NonReciprocalAlternateSchema from a dict
non_reciprocal_alternate_schema_from_dict = NonReciprocalAlternateSchema.from_dict(non_reciprocal_alternate_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


