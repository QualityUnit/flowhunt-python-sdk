# PageTrafficTotalsSchema

One URL's traffic over the window; a field is ``None`` when unmeasured.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**organic_clicks** | **int** |  | [optional] 
**organic_impressions** | **int** |  | [optional] 
**paid_clicks** | **int** |  | [optional] 
**visits** | **int** |  | [optional] 
**conversions** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.page_traffic_totals_schema import PageTrafficTotalsSchema

# TODO update the JSON string below
json = "{}"
# create an instance of PageTrafficTotalsSchema from a JSON string
page_traffic_totals_schema_instance = PageTrafficTotalsSchema.from_json(json)
# print the JSON string representation of the object
print(PageTrafficTotalsSchema.to_json())

# convert the object into a dict
page_traffic_totals_schema_dict = page_traffic_totals_schema_instance.to_dict()
# create an instance of PageTrafficTotalsSchema from a dict
page_traffic_totals_schema_from_dict = PageTrafficTotalsSchema.from_dict(page_traffic_totals_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


