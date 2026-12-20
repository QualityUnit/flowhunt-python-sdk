# GSCAdvancedPageResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **str** |  | 
**clicks** | **float** |  | 
**impressions** | **float** |  | 
**ctr** | **float** |  | 
**position** | **float** |  | [optional] 
**web_clicks** | **float** |  | [optional] 
**web_impressions** | **float** |  | [optional] 
**citations** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.gsc_advanced_page_response import GSCAdvancedPageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GSCAdvancedPageResponse from a JSON string
gsc_advanced_page_response_instance = GSCAdvancedPageResponse.from_json(json)
# print the JSON string representation of the object
print(GSCAdvancedPageResponse.to_json())

# convert the object into a dict
gsc_advanced_page_response_dict = gsc_advanced_page_response_instance.to_dict()
# create an instance of GSCAdvancedPageResponse from a dict
gsc_advanced_page_response_from_dict = GSCAdvancedPageResponse.from_dict(gsc_advanced_page_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


