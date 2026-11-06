# AmICitedEshopTopCustomer

One customer: what they spent, and who they are where the shop knows.  ``customer_key`` is an HMAC of the email and stays what every figure is keyed on. The identity beside it is the importer's fixed mask on an anonymised shop and empty for an order imported before the shop was asked, so a reader can tell a withheld name from a missing one.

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
**customer_email** | **str** |  | [optional] [default to '']
**customer_name** | **str** |  | [optional] [default to '']

## Example

```python
from flowhunt.models.am_i_cited_eshop_top_customer import AmICitedEshopTopCustomer

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopTopCustomer from a JSON string
am_i_cited_eshop_top_customer_instance = AmICitedEshopTopCustomer.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopTopCustomer.to_json())

# convert the object into a dict
am_i_cited_eshop_top_customer_dict = am_i_cited_eshop_top_customer_instance.to_dict()
# create an instance of AmICitedEshopTopCustomer from a dict
am_i_cited_eshop_top_customer_from_dict = AmICitedEshopTopCustomer.from_dict(am_i_cited_eshop_top_customer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


