# AmICitedUnifiedPageValueFigureResponse

One currency- and source-specific page revenue figure.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value_micros** | **int** |  | 
**currency** | **str** |  | 
**value_source** | [**ValueSource**](ValueSource.md) |  | 
**value_basis** | [**ValueBasis**](ValueBasis.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_unified_page_value_figure_response import AmICitedUnifiedPageValueFigureResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedUnifiedPageValueFigureResponse from a JSON string
am_i_cited_unified_page_value_figure_response_instance = AmICitedUnifiedPageValueFigureResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedUnifiedPageValueFigureResponse.to_json())

# convert the object into a dict
am_i_cited_unified_page_value_figure_response_dict = am_i_cited_unified_page_value_figure_response_instance.to_dict()
# create an instance of AmICitedUnifiedPageValueFigureResponse from a dict
am_i_cited_unified_page_value_figure_response_from_dict = AmICitedUnifiedPageValueFigureResponse.from_dict(am_i_cited_unified_page_value_figure_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


