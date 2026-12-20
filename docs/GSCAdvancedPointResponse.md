# GSCAdvancedPointResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**time** | **str** |  | 
**classification** | **str** |  | [optional] 
**provisional** | **bool** |  | 
**clicks** | **float** |  | 
**impressions** | **float** |  | 
**ctr** | **float** |  | 
**position** | **float** |  | [optional] 
**web_clicks** | **float** |  | [optional] 
**web_impressions** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.gsc_advanced_point_response import GSCAdvancedPointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GSCAdvancedPointResponse from a JSON string
gsc_advanced_point_response_instance = GSCAdvancedPointResponse.from_json(json)
# print the JSON string representation of the object
print(GSCAdvancedPointResponse.to_json())

# convert the object into a dict
gsc_advanced_point_response_dict = gsc_advanced_point_response_instance.to_dict()
# create an instance of GSCAdvancedPointResponse from a dict
gsc_advanced_point_response_from_dict = GSCAdvancedPointResponse.from_dict(gsc_advanced_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


