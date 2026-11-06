# CanonicalDisagreesWithGoogleSchema

A page whose declared canonical is not the one Google chose for it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**url_key** | **str** |  | 
**declared_canonical** | **str** |  | 
**google_canonical** | **str** |  | 

## Example

```python
from flowhunt.models.canonical_disagrees_with_google_schema import CanonicalDisagreesWithGoogleSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CanonicalDisagreesWithGoogleSchema from a JSON string
canonical_disagrees_with_google_schema_instance = CanonicalDisagreesWithGoogleSchema.from_json(json)
# print the JSON string representation of the object
print(CanonicalDisagreesWithGoogleSchema.to_json())

# convert the object into a dict
canonical_disagrees_with_google_schema_dict = canonical_disagrees_with_google_schema_instance.to_dict()
# create an instance of CanonicalDisagreesWithGoogleSchema from a dict
canonical_disagrees_with_google_schema_from_dict = CanonicalDisagreesWithGoogleSchema.from_dict(canonical_disagrees_with_google_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


