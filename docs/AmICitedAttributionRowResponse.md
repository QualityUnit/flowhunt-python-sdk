# AmICitedAttributionRowResponse

One channel/source attribution aggregate.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**channel** | **str** |  | 
**visits** | **int** |  | 
**attributed_conversions** | **float** |  | 
**attributed_value_micros** | **int** |  | 
**currency** | **str** |  | 
**unattributed_conversions** | **float** |  | 
**first_time_conversions** | **float** |  | 
**returning_conversions** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_attribution_row_response import AmICitedAttributionRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAttributionRowResponse from a JSON string
am_i_cited_attribution_row_response_instance = AmICitedAttributionRowResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAttributionRowResponse.to_json())

# convert the object into a dict
am_i_cited_attribution_row_response_dict = am_i_cited_attribution_row_response_instance.to_dict()
# create an instance of AmICitedAttributionRowResponse from a dict
am_i_cited_attribution_row_response_from_dict = AmICitedAttributionRowResponse.from_dict(am_i_cited_attribution_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


