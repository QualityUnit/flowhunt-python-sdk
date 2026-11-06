# CannibalizationDateRangeResponse

The inclusive period used by the report.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | **date** |  | 
**end** | **date** |  | 

## Example

```python
from flowhunt.models.cannibalization_date_range_response import CannibalizationDateRangeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CannibalizationDateRangeResponse from a JSON string
cannibalization_date_range_response_instance = CannibalizationDateRangeResponse.from_json(json)
# print the JSON string representation of the object
print(CannibalizationDateRangeResponse.to_json())

# convert the object into a dict
cannibalization_date_range_response_dict = cannibalization_date_range_response_instance.to_dict()
# create an instance of CannibalizationDateRangeResponse from a dict
cannibalization_date_range_response_from_dict = CannibalizationDateRangeResponse.from_dict(cannibalization_date_range_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


