# AmICitedDecayRowResponse

One page, query or directory's click change and what caused it.  ``demand_clicks + rate_clicks`` equals ``delta_clicks`` exactly, and ``position_clicks + ctr_clicks`` equals ``rate_clicks`` wherever the site's own curve covered both of the row's ranks. All four are null on a ``new`` or ``lost`` row: position is undefined without impressions, so there is no expectation on the missing side to subtract.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dimension** | **str** |  | 
**verdict** | [**DecayVerdict**](DecayVerdict.md) |  | 
**current_clicks** | **int** |  | 
**prior_clicks** | **int** |  | 
**delta_clicks** | **int** |  | 
**current_impressions** | **int** |  | 
**prior_impressions** | **int** |  | 
**current_position** | **float** |  | [optional] 
**prior_position** | **float** |  | [optional] 
**current_ctr** | **float** |  | [optional] 
**prior_ctr** | **float** |  | [optional] 
**current_expected_ctr** | **float** |  | [optional] 
**prior_expected_ctr** | **float** |  | [optional] 
**demand_clicks** | **float** |  | [optional] 
**rate_clicks** | **float** |  | [optional] 
**position_clicks** | **float** |  | [optional] 
**ctr_clicks** | **float** |  | [optional] 
**beyond_curve** | **bool** |  | [optional] [default to False]
**confidence** | [**AmICitedDecayConfidenceResponse**](AmICitedDecayConfidenceResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_decay_row_response import AmICitedDecayRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDecayRowResponse from a JSON string
am_i_cited_decay_row_response_instance = AmICitedDecayRowResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedDecayRowResponse.to_json())

# convert the object into a dict
am_i_cited_decay_row_response_dict = am_i_cited_decay_row_response_instance.to_dict()
# create an instance of AmICitedDecayRowResponse from a dict
am_i_cited_decay_row_response_from_dict = AmICitedDecayRowResponse.from_dict(am_i_cited_decay_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


