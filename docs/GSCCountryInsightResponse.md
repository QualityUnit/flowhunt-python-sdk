# GSCCountryInsightResponse

One market whose average rank leaves clicks on the table.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country** | **str** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**ctr** | **float** |  | 
**average_position** | **float** |  | 
**target_position** | **float** |  | 
**target_ctr** | **float** |  | 
**estimated_extra_clicks_per_month** | **int** |  | 

## Example

```python
from flowhunt.models.gsc_country_insight_response import GSCCountryInsightResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GSCCountryInsightResponse from a JSON string
gsc_country_insight_response_instance = GSCCountryInsightResponse.from_json(json)
# print the JSON string representation of the object
print(GSCCountryInsightResponse.to_json())

# convert the object into a dict
gsc_country_insight_response_dict = gsc_country_insight_response_instance.to_dict()
# create an instance of GSCCountryInsightResponse from a dict
gsc_country_insight_response_from_dict = GSCCountryInsightResponse.from_dict(gsc_country_insight_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


