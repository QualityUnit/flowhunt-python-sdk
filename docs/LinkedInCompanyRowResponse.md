# LinkedInCompanyRowResponse

Carry one LinkedIn company ledger entry.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**company_id** | **str** |  | 
**company_name** | **str** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**conversions** | **float** |  | 
**leads** | **int** |  | 
**spend_micros** | **int** |  | 
**campaigns** | **int** |  | 
**first_day** | **date** |  | 
**last_day** | **date** |  | 
**engagement** | **str** |  | 

## Example

```python
from flowhunt.models.linked_in_company_row_response import LinkedInCompanyRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInCompanyRowResponse from a JSON string
linked_in_company_row_response_instance = LinkedInCompanyRowResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInCompanyRowResponse.to_json())

# convert the object into a dict
linked_in_company_row_response_dict = linked_in_company_row_response_instance.to_dict()
# create an instance of LinkedInCompanyRowResponse from a dict
linked_in_company_row_response_from_dict = LinkedInCompanyRowResponse.from_dict(linked_in_company_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


