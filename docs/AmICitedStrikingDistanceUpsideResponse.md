# AmICitedStrikingDistanceUpsideResponse

Which click-through curve the modelled upside used, and how far to trust it.  `provisional` is true until the site's own curve exists (#7661). Both fields travel with every response because a modelled number is indistinguishable from a measured one once it is on screen.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_position** | **float** |  | 
**target_ctr** | **float** |  | 
**ctr_curve** | **str** |  | 
**provisional** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_striking_distance_upside_response import AmICitedStrikingDistanceUpsideResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedStrikingDistanceUpsideResponse from a JSON string
am_i_cited_striking_distance_upside_response_instance = AmICitedStrikingDistanceUpsideResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedStrikingDistanceUpsideResponse.to_json())

# convert the object into a dict
am_i_cited_striking_distance_upside_response_dict = am_i_cited_striking_distance_upside_response_instance.to_dict()
# create an instance of AmICitedStrikingDistanceUpsideResponse from a dict
am_i_cited_striking_distance_upside_response_from_dict = AmICitedStrikingDistanceUpsideResponse.from_dict(am_i_cited_striking_distance_upside_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


