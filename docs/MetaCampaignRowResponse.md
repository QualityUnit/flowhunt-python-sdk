# MetaCampaignRowResponse

Carry one spend-ranked Meta campaign's selected-window delivery.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**link_clicks** | **int** |  | 
**conversions** | **float** |  | 
**conversion_value_micros** | **int** |  | 
**ctr** | **float** |  | 
**cpc_micros** | **float** |  | 
**cpa_micros** | **float** |  | 
**campaign_id** | **str** |  | 
**campaign_name** | **str** |  | 
**spend_share** | **float** |  | 
**first_day** | **date** |  | 
**last_day** | **date** |  | 
**comparison** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] 

## Example

```python
from flowhunt.models.meta_campaign_row_response import MetaCampaignRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaCampaignRowResponse from a JSON string
meta_campaign_row_response_instance = MetaCampaignRowResponse.from_json(json)
# print the JSON string representation of the object
print(MetaCampaignRowResponse.to_json())

# convert the object into a dict
meta_campaign_row_response_dict = meta_campaign_row_response_instance.to_dict()
# create an instance of MetaCampaignRowResponse from a dict
meta_campaign_row_response_from_dict = MetaCampaignRowResponse.from_dict(meta_campaign_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


