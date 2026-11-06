# CannibalizationUrlResponse

One competing URL's period metrics.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**impressions** | **int** |  | 
**impression_share** | **float** |  | 
**clicks** | **int** |  | 
**ctr** | **float** |  | 
**average_position** | **float** |  | 
**position_volatility** | **float** |  | 
**status** | [**CannibalizationStatus**](CannibalizationStatus.md) |  | 
**daily** | [**List[CannibalizationDailyResponse]**](CannibalizationDailyResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.cannibalization_url_response import CannibalizationUrlResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CannibalizationUrlResponse from a JSON string
cannibalization_url_response_instance = CannibalizationUrlResponse.from_json(json)
# print the JSON string representation of the object
print(CannibalizationUrlResponse.to_json())

# convert the object into a dict
cannibalization_url_response_dict = cannibalization_url_response_instance.to_dict()
# create an instance of CannibalizationUrlResponse from a dict
cannibalization_url_response_from_dict = CannibalizationUrlResponse.from_dict(cannibalization_url_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


