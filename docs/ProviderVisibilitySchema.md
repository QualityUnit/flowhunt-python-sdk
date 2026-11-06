# ProviderVisibilitySchema

One AI model's row: progress while running, score once done.  ``status`` is what the UI renders as the per-model loading indicator: ``pending`` → ``querying`` → ``analyzing`` → ``success`` / ``failure``. Every scored field is null until that row reaches ``success``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **str** |  | 
**status** | **str** |  | 
**visibility_score** | **int** |  | [optional] 
**share_of_voice** | **float** |  | [optional] 
**mentioned** | **bool** |  | [optional] 
**sentiment** | **str** |  | [optional] 
**analysis** | **str** |  | [optional] 
**brand_website** | **str** |  | [optional] 
**competitors** | [**List[BrandCompetitorSchema]**](BrandCompetitorSchema.md) |  | [optional] 
**raw_response** | **str** |  | [optional] 
**error** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.provider_visibility_schema import ProviderVisibilitySchema

# TODO update the JSON string below
json = "{}"
# create an instance of ProviderVisibilitySchema from a JSON string
provider_visibility_schema_instance = ProviderVisibilitySchema.from_json(json)
# print the JSON string representation of the object
print(ProviderVisibilitySchema.to_json())

# convert the object into a dict
provider_visibility_schema_dict = provider_visibility_schema_instance.to_dict()
# create an instance of ProviderVisibilitySchema from a dict
provider_visibility_schema_from_dict = ProviderVisibilitySchema.from_dict(provider_visibility_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


