# LinkPartnerDomainsAppendRequest

Domains to append to a partner without replacing older clients' list.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**offered_domains** | **List[str]** | Domains to append to this partner&#39;s existing offer | 

## Example

```python
from flowhunt.models.link_partner_domains_append_request import LinkPartnerDomainsAppendRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LinkPartnerDomainsAppendRequest from a JSON string
link_partner_domains_append_request_instance = LinkPartnerDomainsAppendRequest.from_json(json)
# print the JSON string representation of the object
print(LinkPartnerDomainsAppendRequest.to_json())

# convert the object into a dict
link_partner_domains_append_request_dict = link_partner_domains_append_request_instance.to_dict()
# create an instance of LinkPartnerDomainsAppendRequest from a dict
link_partner_domains_append_request_from_dict = LinkPartnerDomainsAppendRequest.from_dict(link_partner_domains_append_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


