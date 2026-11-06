# LinkedInCompaniesResponse

Carry the LinkedIn company engagement ledger.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] 
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**rows** | [**List[LinkedInCompanyRowResponse]**](LinkedInCompanyRowResponse.md) |  | 
**totals** | [**LinkedInCompanyTotalsResponse**](LinkedInCompanyTotalsResponse.md) |  | 

## Example

```python
from flowhunt.models.linked_in_companies_response import LinkedInCompaniesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInCompaniesResponse from a JSON string
linked_in_companies_response_instance = LinkedInCompaniesResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInCompaniesResponse.to_json())

# convert the object into a dict
linked_in_companies_response_dict = linked_in_companies_response_instance.to_dict()
# create an instance of LinkedInCompaniesResponse from a dict
linked_in_companies_response_from_dict = LinkedInCompaniesResponse.from_dict(linked_in_companies_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


