# AmICitedEshopSegmentCustomer

One customer of a segment, as the table draws them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_key** | **str** |  | 
**segment** | **str** |  | 
**orders** | **int** |  | 
**monetary_micros** | **int** |  | 
**contribution_micros** | **int** |  | 
**first_order_date** | **date** |  | 
**last_order_date** | **date** |  | 
**recency_days** | **int** |  | 
**average_gap_days** | **float** | This customer&#39;s median days between orders over the last five years, orders on one day counting as one visit. Null without a repeat visit, where the gap is unknown rather than zero. | 
**customer_email** | **str** |  | 
**customer_name** | **str** |  | 
**customer_first_name** | **str** |  | 
**customer_last_name** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_segment_customer import AmICitedEshopSegmentCustomer

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentCustomer from a JSON string
am_i_cited_eshop_segment_customer_instance = AmICitedEshopSegmentCustomer.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentCustomer.to_json())

# convert the object into a dict
am_i_cited_eshop_segment_customer_dict = am_i_cited_eshop_segment_customer_instance.to_dict()
# create an instance of AmICitedEshopSegmentCustomer from a dict
am_i_cited_eshop_segment_customer_from_dict = AmICitedEshopSegmentCustomer.from_dict(am_i_cited_eshop_segment_customer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


