# AmICitedEshopHourPreview

One hour of the day, summed over the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hour_of_day** | **int** |  | 
**orders** | **int** |  | 
**revenue_net_micros** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_hour_preview import AmICitedEshopHourPreview

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopHourPreview from a JSON string
am_i_cited_eshop_hour_preview_instance = AmICitedEshopHourPreview.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopHourPreview.to_json())

# convert the object into a dict
am_i_cited_eshop_hour_preview_dict = am_i_cited_eshop_hour_preview_instance.to_dict()
# create an instance of AmICitedEshopHourPreview from a dict
am_i_cited_eshop_hour_preview_from_dict = AmICitedEshopHourPreview.from_dict(am_i_cited_eshop_hour_preview_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


