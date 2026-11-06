# MetaCampaignsResponse

Carry Meta campaign rows, current totals, and optional baseline totals.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**rows** | [**List[MetaCampaignRowResponse]**](MetaCampaignRowResponse.md) |  | 
**totals** | [**AdDeliveryMetricsResponse**](AdDeliveryMetricsResponse.md) |  | 
**filter_options** | [**MetaFilterOptionsResponse**](MetaFilterOptionsResponse.md) |  | 
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] 

## Example

```python
from flowhunt.models.meta_campaigns_response import MetaCampaignsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaCampaignsResponse from a JSON string
meta_campaigns_response_instance = MetaCampaignsResponse.from_json(json)
# print the JSON string representation of the object
print(MetaCampaignsResponse.to_json())

# convert the object into a dict
meta_campaigns_response_dict = meta_campaigns_response_instance.to_dict()
# create an instance of MetaCampaignsResponse from a dict
meta_campaigns_response_from_dict = MetaCampaignsResponse.from_dict(meta_campaigns_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


