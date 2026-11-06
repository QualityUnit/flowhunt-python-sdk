# MetaScalingPayloadResponse

Carry the report sections and their shared attribution statement.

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

## Example

```python
from flowhunt.models.meta_scaling_payload_response import MetaScalingPayloadResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetaScalingPayloadResponse from a JSON string
meta_scaling_payload_response_instance = MetaScalingPayloadResponse.from_json(json)
# print the JSON string representation of the object
print(MetaScalingPayloadResponse.to_json())

# convert the object into a dict
meta_scaling_payload_response_dict = meta_scaling_payload_response_instance.to_dict()
# create an instance of MetaScalingPayloadResponse from a dict
meta_scaling_payload_response_from_dict = MetaScalingPayloadResponse.from_dict(meta_scaling_payload_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


