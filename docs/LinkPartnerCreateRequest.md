# LinkPartnerCreateRequest

A person or company the workspace exchanges links with.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**email** | **str** |  | [optional] 
**company** | **str** |  | [optional] 
**website** | **str** |  | [optional] 
**linkedin** | **str** |  | [optional] 
**x** | **str** |  | [optional] 
**phone** | **str** |  | [optional] 
**note** | **str** |  | [optional] 
**offered_domains** | **List[str]** | Domains this partner can offer, one item per domain | [optional] 
**stage** | [**LinkPartnerStage**](LinkPartnerStage.md) | Outreach stage; contacted when omitted | [optional] 
**next_follow_up_on** | **date** | When to follow up next | [optional] 

## Example

```python
from flowhunt.models.link_partner_create_request import LinkPartnerCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LinkPartnerCreateRequest from a JSON string
link_partner_create_request_instance = LinkPartnerCreateRequest.from_json(json)
# print the JSON string representation of the object
print(LinkPartnerCreateRequest.to_json())

# convert the object into a dict
link_partner_create_request_dict = link_partner_create_request_instance.to_dict()
# create an instance of LinkPartnerCreateRequest from a dict
link_partner_create_request_from_dict = LinkPartnerCreateRequest.from_dict(link_partner_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


