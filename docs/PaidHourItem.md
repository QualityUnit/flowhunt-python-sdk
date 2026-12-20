# PaidHourItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hour** | **int** |  | 
**organic_clicks_with_ads** | **float** |  | [optional] 
**organic_clicks_without_ads** | **float** |  | [optional] 
**hours_with_ads** | **int** |  | 
**hours_without_ads** | **int** |  | 
**paid_clicks** | **float** |  | 

## Example

```python
from flowhunt.models.paid_hour_item import PaidHourItem

# TODO update the JSON string below
json = "{}"
# create an instance of PaidHourItem from a JSON string
paid_hour_item_instance = PaidHourItem.from_json(json)
# print the JSON string representation of the object
print(PaidHourItem.to_json())

# convert the object into a dict
paid_hour_item_dict = paid_hour_item_instance.to_dict()
# create an instance of PaidHourItem from a dict
paid_hour_item_from_dict = PaidHourItem.from_dict(paid_hour_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


