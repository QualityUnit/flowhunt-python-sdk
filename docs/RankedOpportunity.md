# RankedOpportunity

One actionable finding ranked by estimated monthly visits.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | 
**entity** | **str** |  | 
**label** | **str** |  | 
**action** | **str** |  | 
**estimated_monthly_visits** | **float** |  | 
**href** | **str** |  | 

## Example

```python
from flowhunt.models.ranked_opportunity import RankedOpportunity

# TODO update the JSON string below
json = "{}"
# create an instance of RankedOpportunity from a JSON string
ranked_opportunity_instance = RankedOpportunity.from_json(json)
# print the JSON string representation of the object
print(RankedOpportunity.to_json())

# convert the object into a dict
ranked_opportunity_dict = ranked_opportunity_instance.to_dict()
# create an instance of RankedOpportunity from a dict
ranked_opportunity_from_dict = RankedOpportunity.from_dict(ranked_opportunity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


