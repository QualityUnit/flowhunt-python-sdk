# CampaignBlock

One content block. Fields are per-type and all optional but `type`.  Deliberately loose rather than a discriminated union: the renderer already ignores what a block type does not use, and a strict union would reject a campaign the moment the block catalogue grew.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | 
**text** | **str** |  | [optional] 
**heading** | **str** |  | [optional] 
**background** | **str** |  | [optional] 
**button_color** | **str** |  | [optional] 
**button_text** | **str** |  | [optional] 
**url** | **str** |  | [optional] 
**src** | **str** |  | [optional] 
**alt** | **str** |  | [optional] 
**href** | **str** |  | [optional] 
**html** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.campaign_block import CampaignBlock

# TODO update the JSON string below
json = "{}"
# create an instance of CampaignBlock from a JSON string
campaign_block_instance = CampaignBlock.from_json(json)
# print the JSON string representation of the object
print(CampaignBlock.to_json())

# convert the object into a dict
campaign_block_dict = campaign_block_instance.to_dict()
# create an instance of CampaignBlock from a dict
campaign_block_from_dict = CampaignBlock.from_dict(campaign_block_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


