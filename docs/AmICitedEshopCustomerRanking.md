# AmICitedEshopCustomerRanking

Where this customer stands against the shop's other customers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**revenue_percentile** | **float** | Ascending: 0.98 means they spent more than 98% of the shop&#39;s customers. Null when their standing has not been computed, which zero -- the smallest customer&#39;s real score -- must not stand in for. | 
**orders_percentile** | **float** |  | 
**contribution_percentile** | **float** |  | 
**customers** | **int** |  | 
**avg_monetary_micros** | **float** |  | 
**avg_frequency** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_customer_ranking import AmICitedEshopCustomerRanking

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCustomerRanking from a JSON string
am_i_cited_eshop_customer_ranking_instance = AmICitedEshopCustomerRanking.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCustomerRanking.to_json())

# convert the object into a dict
am_i_cited_eshop_customer_ranking_dict = am_i_cited_eshop_customer_ranking_instance.to_dict()
# create an instance of AmICitedEshopCustomerRanking from a dict
am_i_cited_eshop_customer_ranking_from_dict = AmICitedEshopCustomerRanking.from_dict(am_i_cited_eshop_customer_ranking_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


