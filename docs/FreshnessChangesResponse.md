# FreshnessChangesResponse

A page of URL changes for one host-day.  ``total`` is what is *stored* for the day (capped per host-day); the exact counts live on the daily row, which is why the UI says \"first N of M\".

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**day** | **date** |  | 
**event** | **str** |  | [optional] 
**total** | **int** |  | 
**limit** | **int** |  | 
**offset** | **int** |  | 
**events** | [**List[FreshnessUrlEventSchema]**](FreshnessUrlEventSchema.md) |  | 

## Example

```python
from flowhunt.models.freshness_changes_response import FreshnessChangesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FreshnessChangesResponse from a JSON string
freshness_changes_response_instance = FreshnessChangesResponse.from_json(json)
# print the JSON string representation of the object
print(FreshnessChangesResponse.to_json())

# convert the object into a dict
freshness_changes_response_dict = freshness_changes_response_instance.to_dict()
# create an instance of FreshnessChangesResponse from a dict
freshness_changes_response_from_dict = FreshnessChangesResponse.from_dict(freshness_changes_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


