# MmmSourceMetadataResponse

Represent MmmSourceMetadataResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**outcomes** | [**List[MmmSourceOutcomeResponse]**](MmmSourceOutcomeResponse.md) |  | 
**channels** | [**List[MmmSourceChannelResponse]**](MmmSourceChannelResponse.md) |  | 
**custom_costs_available** | **bool** |  | 
**custom_costs** | [**List[MmmCustomCostSourceResponse]**](MmmCustomCostSourceResponse.md) |  | [optional] 
**marketing_channels** | [**List[MmmMarketingChannelSourceResponse]**](MmmMarketingChannelSourceResponse.md) |  | [optional] 
**organic_channel_keys** | [**List[MmmOrganicChannelKeyResponse]**](MmmOrganicChannelKeyResponse.md) |  | [optional] 
**connections** | [**List[MmmSourceConnectionResponse]**](MmmSourceConnectionResponse.md) |  | [optional] 
**conversions** | [**List[MmmConversionSourceResponse]**](MmmConversionSourceResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.mmm_source_metadata_response import MmmSourceMetadataResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmSourceMetadataResponse from a JSON string
mmm_source_metadata_response_instance = MmmSourceMetadataResponse.from_json(json)
# print the JSON string representation of the object
print(MmmSourceMetadataResponse.to_json())

# convert the object into a dict
mmm_source_metadata_response_dict = mmm_source_metadata_response_instance.to_dict()
# create an instance of MmmSourceMetadataResponse from a dict
mmm_source_metadata_response_from_dict = MmmSourceMetadataResponse.from_dict(mmm_source_metadata_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


