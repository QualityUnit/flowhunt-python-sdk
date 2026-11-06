# AmICitedAdDeliveryPoint

Daily measured ad delivery for one platform.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**ad_platform** | **str** |  | 
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**reach** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ad_delivery_point import AmICitedAdDeliveryPoint

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAdDeliveryPoint from a JSON string
am_i_cited_ad_delivery_point_instance = AmICitedAdDeliveryPoint.from_json(json)
# print the JSON string representation of the object
print(AmICitedAdDeliveryPoint.to_json())

# convert the object into a dict
am_i_cited_ad_delivery_point_dict = am_i_cited_ad_delivery_point_instance.to_dict()
# create an instance of AmICitedAdDeliveryPoint from a dict
am_i_cited_ad_delivery_point_from_dict = AmICitedAdDeliveryPoint.from_dict(am_i_cited_ad_delivery_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


