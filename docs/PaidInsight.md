# PaidInsight


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **date** |  | 
**end_date** | **date** |  | 
**report** | **str** |  | 
**points** | [**List[PaidPoint]**](PaidPoint.md) |  | 
**hours** | [**List[PaidHourItem]**](PaidHourItem.md) |  | 
**currency** | **str** |  | [optional] 
**restricted** | **bool** |  | 

## Example

```python
from flowhunt.models.paid_insight import PaidInsight

# TODO update the JSON string below
json = "{}"
# create an instance of PaidInsight from a JSON string
paid_insight_instance = PaidInsight.from_json(json)
# print the JSON string representation of the object
print(PaidInsight.to_json())

# convert the object into a dict
paid_insight_dict = paid_insight_instance.to_dict()
# create an instance of PaidInsight from a dict
paid_insight_from_dict = PaidInsight.from_dict(paid_insight_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


