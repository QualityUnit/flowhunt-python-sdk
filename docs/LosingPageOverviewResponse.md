# LosingPageOverviewResponse

Serialize one declining page and nearby annotations.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **str** |  | 
**current_clicks** | **int** |  | 
**previous_clicks** | **int** |  | 
**delta_clicks** | **int** |  | 
**delta_percent** | **float** |  | [optional] 
**annotations** | [**List[AnnotationOverviewResponse]**](AnnotationOverviewResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.losing_page_overview_response import LosingPageOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LosingPageOverviewResponse from a JSON string
losing_page_overview_response_instance = LosingPageOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(LosingPageOverviewResponse.to_json())

# convert the object into a dict
losing_page_overview_response_dict = losing_page_overview_response_instance.to_dict()
# create an instance of LosingPageOverviewResponse from a dict
losing_page_overview_response_from_dict = LosingPageOverviewResponse.from_dict(losing_page_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


