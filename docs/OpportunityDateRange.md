# OpportunityDateRange

Inclusive date window represented by the overview response.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | **date** |  | 
**end** | **date** |  | 

## Example

```python
from flowhunt.models.opportunity_date_range import OpportunityDateRange

# TODO update the JSON string below
json = "{}"
# create an instance of OpportunityDateRange from a JSON string
opportunity_date_range_instance = OpportunityDateRange.from_json(json)
# print the JSON string representation of the object
print(OpportunityDateRange.to_json())

# convert the object into a dict
opportunity_date_range_dict = opportunity_date_range_instance.to_dict()
# create an instance of OpportunityDateRange from a dict
opportunity_date_range_from_dict = OpportunityDateRange.from_dict(opportunity_date_range_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


