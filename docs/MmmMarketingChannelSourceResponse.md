# MmmMarketingChannelSourceResponse

A custom marketing channel a model can map as one channel (#10201).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**kind** | **str** |  | 
**ad_platform** | **str** |  | [optional] 
**cost_count** | **int** |  | 
**first_date** | **date** |  | [optional] 
**last_date** | **date** |  | [optional] 
**currency** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.mmm_marketing_channel_source_response import MmmMarketingChannelSourceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmMarketingChannelSourceResponse from a JSON string
mmm_marketing_channel_source_response_instance = MmmMarketingChannelSourceResponse.from_json(json)
# print the JSON string representation of the object
print(MmmMarketingChannelSourceResponse.to_json())

# convert the object into a dict
mmm_marketing_channel_source_response_dict = mmm_marketing_channel_source_response_instance.to_dict()
# create an instance of MmmMarketingChannelSourceResponse from a dict
mmm_marketing_channel_source_response_from_dict = MmmMarketingChannelSourceResponse.from_dict(mmm_marketing_channel_source_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


