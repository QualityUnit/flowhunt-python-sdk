# AmICitedBlendedAcquisition

Connected-platform spend against measured new customers and shop revenue.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**included_platforms** | **List[str]** |  | 
**included_custom_channels** | **List[str]** | Custom marketing channels whose spend is in total_spend_micros | [optional] 
**missing_platforms** | **List[str]** |  | 
**unobserved_platforms** | **List[str]** |  | 
**unavailable_reasons** | **List[str]** |  | 
**is_partial** | **bool** |  | 
**total_spend_micros** | **int** |  | 
**new_customers** | **int** |  | 
**revenue_micros** | **int** |  | 
**cac_micros** | **float** |  | 
**blended_roas** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_blended_acquisition import AmICitedBlendedAcquisition

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedBlendedAcquisition from a JSON string
am_i_cited_blended_acquisition_instance = AmICitedBlendedAcquisition.from_json(json)
# print the JSON string representation of the object
print(AmICitedBlendedAcquisition.to_json())

# convert the object into a dict
am_i_cited_blended_acquisition_dict = am_i_cited_blended_acquisition_instance.to_dict()
# create an instance of AmICitedBlendedAcquisition from a dict
am_i_cited_blended_acquisition_from_dict = AmICitedBlendedAcquisition.from_dict(am_i_cited_blended_acquisition_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


