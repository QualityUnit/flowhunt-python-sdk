# AmICitedAuthorityDateRangeResponse

The inclusive window the report was read over.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | **date** |  | 
**end** | **date** |  | 

## Example

```python
from flowhunt.models.am_i_cited_authority_date_range_response import AmICitedAuthorityDateRangeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAuthorityDateRangeResponse from a JSON string
am_i_cited_authority_date_range_response_instance = AmICitedAuthorityDateRangeResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAuthorityDateRangeResponse.to_json())

# convert the object into a dict
am_i_cited_authority_date_range_response_dict = am_i_cited_authority_date_range_response_instance.to_dict()
# create an instance of AmICitedAuthorityDateRangeResponse from a dict
am_i_cited_authority_date_range_response_from_dict = AmICitedAuthorityDateRangeResponse.from_dict(am_i_cited_authority_date_range_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


