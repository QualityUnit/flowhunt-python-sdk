# BacklinkStatisticsTotalsSchema

Totals of one window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**added** | **int** |  | 
**gained** | **int** |  | 
**restored** | **int** |  | 
**lost** | **int** |  | 
**unreachable** | **int** |  | 
**average_domain_rank** | **float** |  | [optional] 
**domain_ranked** | **int** |  | 
**dofollow** | **int** |  | 
**typed** | **int** |  | 

## Example

```python
from flowhunt.models.backlink_statistics_totals_schema import BacklinkStatisticsTotalsSchema

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkStatisticsTotalsSchema from a JSON string
backlink_statistics_totals_schema_instance = BacklinkStatisticsTotalsSchema.from_json(json)
# print the JSON string representation of the object
print(BacklinkStatisticsTotalsSchema.to_json())

# convert the object into a dict
backlink_statistics_totals_schema_dict = backlink_statistics_totals_schema_instance.to_dict()
# create an instance of BacklinkStatisticsTotalsSchema from a dict
backlink_statistics_totals_schema_from_dict = BacklinkStatisticsTotalsSchema.from_dict(backlink_statistics_totals_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


