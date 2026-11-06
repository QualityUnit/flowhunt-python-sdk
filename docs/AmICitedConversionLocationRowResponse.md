# AmICitedConversionLocationRowResponse

One attributed geography aggregate.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country** | **str** |  | 
**region** | **str** |  | 
**city** | **str** |  | 
**attributed_conversions** | **float** |  | 
**attributed_value_micros** | **int** |  | 
**currency** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_conversion_location_row_response import AmICitedConversionLocationRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedConversionLocationRowResponse from a JSON string
am_i_cited_conversion_location_row_response_instance = AmICitedConversionLocationRowResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedConversionLocationRowResponse.to_json())

# convert the object into a dict
am_i_cited_conversion_location_row_response_dict = am_i_cited_conversion_location_row_response_instance.to_dict()
# create an instance of AmICitedConversionLocationRowResponse from a dict
am_i_cited_conversion_location_row_response_from_dict = AmICitedConversionLocationRowResponse.from_dict(am_i_cited_conversion_location_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


