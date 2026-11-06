# AmICitedEshopSegmentCustomersResponse

One page of customers, and how many the filter matched.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customers** | [**List[AmICitedEshopSegmentCustomer]**](AmICitedEshopSegmentCustomer.md) |  | 
**total** | **int** | Customers matching the filter, not the page — so the table can say how far through the segment the reader is. | 
**offset** | **int** |  | 
**limit** | **int** |  | 
**max_page_size** | **int** |  | 
**recency** | [**List[AmICitedEshopSegmentRecencyBand]**](AmICitedEshopSegmentRecencyBand.md) | How the whole filter is distributed by days since the last order — the segment&#39;s shape, not the page&#39;s. | 
**currency_code** | **str** |  | 
**stores_customer_identity** | **bool** | False when this shop imports its customers anonymised, in which case every identity field carries the mask and the export is off. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_segment_customers_response import AmICitedEshopSegmentCustomersResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentCustomersResponse from a JSON string
am_i_cited_eshop_segment_customers_response_instance = AmICitedEshopSegmentCustomersResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentCustomersResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_segment_customers_response_dict = am_i_cited_eshop_segment_customers_response_instance.to_dict()
# create an instance of AmICitedEshopSegmentCustomersResponse from a dict
am_i_cited_eshop_segment_customers_response_from_dict = AmICitedEshopSegmentCustomersResponse.from_dict(am_i_cited_eshop_segment_customers_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


