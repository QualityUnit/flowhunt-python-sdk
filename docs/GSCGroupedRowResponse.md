# GSCGroupedRowResponse

One query, page, country, device, or directory report row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**ctr** | **float** |  | 
**average_position** | **float** |  | 
**dimension** | **str** |  | 
**url_count** | **int** |  | [optional] 
**comparison_clicks** | **int** |  | [optional] 
**comparison_impressions** | **int** |  | [optional] 
**comparison_ctr** | **float** |  | [optional] 
**comparison_average_position** | **float** |  | [optional] 
**intent** | **str** |  | [optional] 
**intent_confidence** | **float** |  | [optional] 
**search_demand** | **int** |  | [optional] 
**search_demand_status** | **str** |  | [optional] 
**page_type** | **str** |  | [optional] 
**content_format** | **str** |  | [optional] 
**content_angle** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.gsc_grouped_row_response import GSCGroupedRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GSCGroupedRowResponse from a JSON string
gsc_grouped_row_response_instance = GSCGroupedRowResponse.from_json(json)
# print the JSON string representation of the object
print(GSCGroupedRowResponse.to_json())

# convert the object into a dict
gsc_grouped_row_response_dict = gsc_grouped_row_response_instance.to_dict()
# create an instance of GSCGroupedRowResponse from a dict
gsc_grouped_row_response_from_dict = GSCGroupedRowResponse.from_dict(gsc_grouped_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


