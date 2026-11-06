# NonCanonicalWithImpressionsSchema

A page that names another page as canonical and still earns impressions.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**url_key** | **str** |  | 
**canonical_url** | **str** |  | 
**organic_impressions** | **int** |  | 

## Example

```python
from flowhunt.models.non_canonical_with_impressions_schema import NonCanonicalWithImpressionsSchema

# TODO update the JSON string below
json = "{}"
# create an instance of NonCanonicalWithImpressionsSchema from a JSON string
non_canonical_with_impressions_schema_instance = NonCanonicalWithImpressionsSchema.from_json(json)
# print the JSON string representation of the object
print(NonCanonicalWithImpressionsSchema.to_json())

# convert the object into a dict
non_canonical_with_impressions_schema_dict = non_canonical_with_impressions_schema_instance.to_dict()
# create an instance of NonCanonicalWithImpressionsSchema from a dict
non_canonical_with_impressions_schema_from_dict = NonCanonicalWithImpressionsSchema.from_dict(non_canonical_with_impressions_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


