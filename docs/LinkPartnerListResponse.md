# LinkPartnerListResponse

Every link partner of the workspace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**partners** | [**List[LinkPartnerSchema]**](LinkPartnerSchema.md) |  | 

## Example

```python
from flowhunt.models.link_partner_list_response import LinkPartnerListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkPartnerListResponse from a JSON string
link_partner_list_response_instance = LinkPartnerListResponse.from_json(json)
# print the JSON string representation of the object
print(LinkPartnerListResponse.to_json())

# convert the object into a dict
link_partner_list_response_dict = link_partner_list_response_instance.to_dict()
# create an instance of LinkPartnerListResponse from a dict
link_partner_list_response_from_dict = LinkPartnerListResponse.from_dict(link_partner_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


