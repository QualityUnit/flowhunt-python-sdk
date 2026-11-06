# OpportunityTypeSummary

Bounded source count, availability and comparable recovery estimate.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | 
**status** | **str** |  | 
**count** | **int** |  | 
**estimated_monthly_visits** | **float** |  | [optional] 
**method** | **str** |  | 
**sampled** | **bool** |  | 

## Example

```python
from flowhunt.models.opportunity_type_summary import OpportunityTypeSummary

# TODO update the JSON string below
json = "{}"
# create an instance of OpportunityTypeSummary from a JSON string
opportunity_type_summary_instance = OpportunityTypeSummary.from_json(json)
# print the JSON string representation of the object
print(OpportunityTypeSummary.to_json())

# convert the object into a dict
opportunity_type_summary_dict = opportunity_type_summary_instance.to_dict()
# create an instance of OpportunityTypeSummary from a dict
opportunity_type_summary_from_dict = OpportunityTypeSummary.from_dict(opportunity_type_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


