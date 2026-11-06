# MmmPriorMetadata

Explicit prior choices needed to reproduce and interpret one fit.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**media_effects_distribution** | **str** |  | 
**paid_media_prior_type** | **str** |  | 
**organic_media_prior_type** | **str** |  | [optional] 
**coefficient_prior_location** | **float** |  | [optional] 
**coefficient_prior_scale** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.mmm_prior_metadata import MmmPriorMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of MmmPriorMetadata from a JSON string
mmm_prior_metadata_instance = MmmPriorMetadata.from_json(json)
# print the JSON string representation of the object
print(MmmPriorMetadata.to_json())

# convert the object into a dict
mmm_prior_metadata_dict = mmm_prior_metadata_instance.to_dict()
# create an instance of MmmPriorMetadata from a dict
mmm_prior_metadata_from_dict = MmmPriorMetadata.from_dict(mmm_prior_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


