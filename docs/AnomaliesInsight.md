# AnomaliesInsight


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **date** |  | 
**end_date** | **date** |  | 
**report** | **str** |  | 
**points** | [**List[AnomalyPoint]**](AnomalyPoint.md) |  | 
**incidents** | [**List[AnomalyIncident]**](AnomalyIncident.md) |  | 
**revenue_per_click** | **float** |  | [optional] 
**currency** | **str** |  | [optional] 
**has_orders** | **bool** |  | 

## Example

```python
from flowhunt.models.anomalies_insight import AnomaliesInsight

# TODO update the JSON string below
json = "{}"
# create an instance of AnomaliesInsight from a JSON string
anomalies_insight_instance = AnomaliesInsight.from_json(json)
# print the JSON string representation of the object
print(AnomaliesInsight.to_json())

# convert the object into a dict
anomalies_insight_dict = anomalies_insight_instance.to_dict()
# create an instance of AnomaliesInsight from a dict
anomalies_insight_from_dict = AnomaliesInsight.from_dict(anomalies_insight_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


