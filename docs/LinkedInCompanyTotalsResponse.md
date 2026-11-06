# LinkedInCompanyTotalsResponse

Carry company reach and engagement totals.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**companies** | **int** |  | 
**engaged** | **int** |  | 
**converted** | **int** |  | 
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 

## Example

```python
from flowhunt.models.linked_in_company_totals_response import LinkedInCompanyTotalsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInCompanyTotalsResponse from a JSON string
linked_in_company_totals_response_instance = LinkedInCompanyTotalsResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInCompanyTotalsResponse.to_json())

# convert the object into a dict
linked_in_company_totals_response_dict = linked_in_company_totals_response_instance.to_dict()
# create an instance of LinkedInCompanyTotalsResponse from a dict
linked_in_company_totals_response_from_dict = LinkedInCompanyTotalsResponse.from_dict(linked_in_company_totals_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


