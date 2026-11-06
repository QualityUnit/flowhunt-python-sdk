# CannibalizationDetailResponse

Everything known about one query's competing URLs.  ``query`` is null when that query has no competition in the window, which a stale link or a shortened date range both produce.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | [**WarehousePlatform**](WarehousePlatform.md) |  | 
**date_range** | [**CannibalizationDateRangeResponse**](CannibalizationDateRangeResponse.md) |  | 
**query** | [**CannibalizationQueryResponse**](CannibalizationQueryResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.cannibalization_detail_response import CannibalizationDetailResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CannibalizationDetailResponse from a JSON string
cannibalization_detail_response_instance = CannibalizationDetailResponse.from_json(json)
# print the JSON string representation of the object
print(CannibalizationDetailResponse.to_json())

# convert the object into a dict
cannibalization_detail_response_dict = cannibalization_detail_response_instance.to_dict()
# create an instance of CannibalizationDetailResponse from a dict
cannibalization_detail_response_from_dict = CannibalizationDetailResponse.from_dict(cannibalization_detail_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


