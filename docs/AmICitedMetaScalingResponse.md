# AmICitedMetaScalingResponse

Add an optional independently analyzed baseline window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**attribution_basis** | **str** |  | 
**spend_tiers** | [**List[MetaScalingSpendTierResponse]**](MetaScalingSpendTierResponse.md) |  | 
**marginal_cac** | [**List[MetaScalingMarginalCacResponse]**](MetaScalingMarginalCacResponse.md) |  | 
**scale_steps** | [**List[MetaScalingStepResponse]**](MetaScalingStepResponse.md) |  | 
**customer_value_by_spend_tier** | [**List[MetaScalingCustomerValueResponse]**](MetaScalingCustomerValueResponse.md) |  | 
**mature_ltv_curve** | [**List[MetaScalingLtvPointResponse]**](MetaScalingLtvPointResponse.md) |  | 
**spend_corridor** | [**MetaScalingSpendCorridorResponse**](MetaScalingSpendCorridorResponse.md) |  | 
**current_spend** | [**MetaScalingCurrentSpendResponse**](MetaScalingCurrentSpendResponse.md) |  | 
**cac_ceilings** | [**MetaScalingCacCeilingsResponse**](MetaScalingCacCeilingsResponse.md) |  | 
**profit_deltas** | [**List[MetaScalingProfitDeltaResponse]**](MetaScalingProfitDeltaResponse.md) |  | 
**account_action** | [**MetaScalingAccountActionResponse**](MetaScalingAccountActionResponse.md) |  | 
**summary** | [**MetaScalingSummaryResponse**](MetaScalingSummaryResponse.md) |  | 
**comparison** | [**MetaScalingPayloadResponse**](MetaScalingPayloadResponse.md) |  | [optional] 
**filter_options** | [**MetaFilterOptionsResponse**](MetaFilterOptionsResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_meta_scaling_response import AmICitedMetaScalingResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMetaScalingResponse from a JSON string
am_i_cited_meta_scaling_response_instance = AmICitedMetaScalingResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedMetaScalingResponse.to_json())

# convert the object into a dict
am_i_cited_meta_scaling_response_dict = am_i_cited_meta_scaling_response_instance.to_dict()
# create an instance of AmICitedMetaScalingResponse from a dict
am_i_cited_meta_scaling_response_from_dict = AmICitedMetaScalingResponse.from_dict(am_i_cited_meta_scaling_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


