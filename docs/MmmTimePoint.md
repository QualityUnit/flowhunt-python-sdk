# MmmTimePoint

Observed and posterior weekly outcome decomposition.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**week_start** | **date** |  | 
**actual** | **float** |  | 
**expected** | [**CredibleInterval**](CredibleInterval.md) |  | 
**baseline** | [**CredibleInterval**](CredibleInterval.md) |  | 
**incremental** | [**CredibleInterval**](CredibleInterval.md) |  | 
**paid_incremental** | [**CredibleInterval**](CredibleInterval.md) |  | [optional] 
**organic_incremental** | [**CredibleInterval**](CredibleInterval.md) |  | [optional] 
**organic_activity** | **float** |  | [optional] 
**spend_micros** | **int** |  | [optional] 
**incremental_cost_per_outcome** | [**CredibleInterval**](CredibleInterval.md) |  | [optional] 

## Example

```python
from flowhunt.models.mmm_time_point import MmmTimePoint

# TODO update the JSON string below
json = "{}"
# create an instance of MmmTimePoint from a JSON string
mmm_time_point_instance = MmmTimePoint.from_json(json)
# print the JSON string representation of the object
print(MmmTimePoint.to_json())

# convert the object into a dict
mmm_time_point_dict = mmm_time_point_instance.to_dict()
# create an instance of MmmTimePoint from a dict
mmm_time_point_from_dict = MmmTimePoint.from_dict(mmm_time_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


