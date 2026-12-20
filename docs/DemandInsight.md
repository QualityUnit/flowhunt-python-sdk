# DemandInsight


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **date** |  | 
**end_date** | **date** |  | 
**report** | **str** |  | 
**timezone** | **str** |  | 
**cells** | [**List[DemandCellItem]**](DemandCellItem.md) |  | 
**countries** | [**List[CountryHourItem]**](CountryHourItem.md) |  | 

## Example

```python
from flowhunt.models.demand_insight import DemandInsight

# TODO update the JSON string below
json = "{}"
# create an instance of DemandInsight from a JSON string
demand_insight_instance = DemandInsight.from_json(json)
# print the JSON string representation of the object
print(DemandInsight.to_json())

# convert the object into a dict
demand_insight_dict = demand_insight_instance.to_dict()
# create an instance of DemandInsight from a dict
demand_insight_from_dict = DemandInsight.from_dict(demand_insight_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


