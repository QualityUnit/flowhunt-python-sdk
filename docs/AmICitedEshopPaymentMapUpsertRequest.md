# AmICitedEshopPaymentMapUpsertRequest

Mapped payment methods for one platform.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | [**EshopPlatform**](EshopPlatform.md) |  | 
**entries** | [**List[AmICitedEshopPaymentMapEntry]**](AmICitedEshopPaymentMapEntry.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_payment_map_upsert_request import AmICitedEshopPaymentMapUpsertRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopPaymentMapUpsertRequest from a JSON string
am_i_cited_eshop_payment_map_upsert_request_instance = AmICitedEshopPaymentMapUpsertRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopPaymentMapUpsertRequest.to_json())

# convert the object into a dict
am_i_cited_eshop_payment_map_upsert_request_dict = am_i_cited_eshop_payment_map_upsert_request_instance.to_dict()
# create an instance of AmICitedEshopPaymentMapUpsertRequest from a dict
am_i_cited_eshop_payment_map_upsert_request_from_dict = AmICitedEshopPaymentMapUpsertRequest.from_dict(am_i_cited_eshop_payment_map_upsert_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


