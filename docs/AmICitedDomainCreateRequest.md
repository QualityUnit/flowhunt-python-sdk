# AmICitedDomainCreateRequest

Schema for creating an AmICited domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**homepage_url** | **str** | Full homepage URL of the domain. | 
**brand_name** | **str** | Optional brand name. If omitted, one is guessed from the domain. | [optional] 
**tags** | **List[str]** |  | [optional] 
**alert_settings** | [**AmICitedAlertSettings**](AmICitedAlertSettings.md) |  | [optional] 
**visibility_only** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_domain_create_request import AmICitedDomainCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDomainCreateRequest from a JSON string
am_i_cited_domain_create_request_instance = AmICitedDomainCreateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedDomainCreateRequest.to_json())

# convert the object into a dict
am_i_cited_domain_create_request_dict = am_i_cited_domain_create_request_instance.to_dict()
# create an instance of AmICitedDomainCreateRequest from a dict
am_i_cited_domain_create_request_from_dict = AmICitedDomainCreateRequest.from_dict(am_i_cited_domain_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


