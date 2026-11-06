# AmICitedEshopCustomerIdentityRequest

Whether this shop's customers may be stored as themselves.  Its own request, and deliberately carrying nothing else: the decision is made while the shop is being connected, before a reporting currency has been chosen, so a schema that also demanded one would refuse it at exactly the moment it is taken.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**store_customer_identity** | **bool** | False -- the default every domain keeps -- is the importer&#39;s standing behaviour: an HMAC of the email and no personal data at all. True is an explicit decision to accept personal data. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_customer_identity_request import AmICitedEshopCustomerIdentityRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCustomerIdentityRequest from a JSON string
am_i_cited_eshop_customer_identity_request_instance = AmICitedEshopCustomerIdentityRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCustomerIdentityRequest.to_json())

# convert the object into a dict
am_i_cited_eshop_customer_identity_request_dict = am_i_cited_eshop_customer_identity_request_instance.to_dict()
# create an instance of AmICitedEshopCustomerIdentityRequest from a dict
am_i_cited_eshop_customer_identity_request_from_dict = AmICitedEshopCustomerIdentityRequest.from_dict(am_i_cited_eshop_customer_identity_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


