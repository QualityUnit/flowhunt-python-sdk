# AmICitedEshopStatusMapUpsertRequest

Mapped order statuses for one platform.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | [**EshopPlatform**](EshopPlatform.md) |  | 
**entries** | [**List[AmICitedEshopStatusMapEntry]**](AmICitedEshopStatusMapEntry.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_status_map_upsert_request import AmICitedEshopStatusMapUpsertRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopStatusMapUpsertRequest from a JSON string
am_i_cited_eshop_status_map_upsert_request_instance = AmICitedEshopStatusMapUpsertRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopStatusMapUpsertRequest.to_json())

# convert the object into a dict
am_i_cited_eshop_status_map_upsert_request_dict = am_i_cited_eshop_status_map_upsert_request_instance.to_dict()
# create an instance of AmICitedEshopStatusMapUpsertRequest from a dict
am_i_cited_eshop_status_map_upsert_request_from_dict = AmICitedEshopStatusMapUpsertRequest.from_dict(am_i_cited_eshop_status_map_upsert_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


