# PageFamilyHealthResponse

One page of every hreflang/canonical anomaly, per check, with its own total.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**non_reciprocal_alternates** | [**List[NonReciprocalAlternateSchema]**](NonReciprocalAlternateSchema.md) |  | 
**non_reciprocal_alternates_total** | **int** |  | 
**alternates_to_bad_targets** | [**List[AlternateToBadTargetSchema]**](AlternateToBadTargetSchema.md) |  | 
**alternates_to_bad_targets_total** | **int** |  | 
**missing_self_references** | [**List[MissingSelfReferenceSchema]**](MissingSelfReferenceSchema.md) |  | 
**missing_self_references_total** | **int** |  | 
**duplicate_x_default** | [**List[DuplicateXDefaultSchema]**](DuplicateXDefaultSchema.md) |  | 
**duplicate_x_default_total** | **int** |  | 
**contested_urls** | [**List[ContestedUrlSchema]**](ContestedUrlSchema.md) |  | 
**contested_urls_total** | **int** |  | 
**canonical_disagrees_with_google** | [**List[CanonicalDisagreesWithGoogleSchema]**](CanonicalDisagreesWithGoogleSchema.md) |  | 
**canonical_disagrees_with_google_total** | **int** |  | 
**non_canonical_with_impressions** | [**List[NonCanonicalWithImpressionsSchema]**](NonCanonicalWithImpressionsSchema.md) |  | 
**non_canonical_with_impressions_total** | **int** |  | 
**limit** | **int** |  | 
**offset** | **int** |  | 
**date_range** | [**PageFamilyDateRangeSchema**](PageFamilyDateRangeSchema.md) |  | 

## Example

```python
from flowhunt.models.page_family_health_response import PageFamilyHealthResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PageFamilyHealthResponse from a JSON string
page_family_health_response_instance = PageFamilyHealthResponse.from_json(json)
# print the JSON string representation of the object
print(PageFamilyHealthResponse.to_json())

# convert the object into a dict
page_family_health_response_dict = page_family_health_response_instance.to_dict()
# create an instance of PageFamilyHealthResponse from a dict
page_family_health_response_from_dict = PageFamilyHealthResponse.from_dict(page_family_health_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


