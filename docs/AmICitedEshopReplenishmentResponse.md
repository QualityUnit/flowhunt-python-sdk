# AmICitedEshopReplenishmentResponse

The ranked, capped replenishment worklist.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**candidates** | [**List[AmICitedEshopReplenishmentCandidate]**](AmICitedEshopReplenishmentCandidate.md) |  | 
**currency_code** | **str** |  | 
**eligible_total** | **int** | How many customer x product pairs were due before the cap was applied. | 
**cut** | **int** | How many of them did not make this response -- zero when everyone due fit inside the cap. Stated so a capped list is never read as the whole one. | 
**max_candidates** | **int** | The cap this response was cut to. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_replenishment_response import AmICitedEshopReplenishmentResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopReplenishmentResponse from a JSON string
am_i_cited_eshop_replenishment_response_instance = AmICitedEshopReplenishmentResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopReplenishmentResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_replenishment_response_dict = am_i_cited_eshop_replenishment_response_instance.to_dict()
# create an instance of AmICitedEshopReplenishmentResponse from a dict
am_i_cited_eshop_replenishment_response_from_dict = AmICitedEshopReplenishmentResponse.from_dict(am_i_cited_eshop_replenishment_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


