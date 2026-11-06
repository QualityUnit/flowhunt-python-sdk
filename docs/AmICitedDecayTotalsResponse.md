# AmICitedDecayTotalsResponse

The site's own click change, split the same way every row is.  ``demand + rate + new_clicks - lost_clicks + unattributed_clicks`` equals the site's click delta exactly, and ``position + ctr + unsplit_rate`` equals ``rate`` exactly. ``unsplit_rate`` is the rate effect of rows the curve could not split — a rank the fit never published, or a workspace with no fit at all, where it is the whole of ``rate``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**demand** | **float** |  | 
**rate** | **float** |  | 
**position** | **float** |  | 
**ctr** | **float** |  | 
**unsplit_rate** | **float** |  | 
**new_clicks** | **int** |  | 
**lost_clicks** | **int** |  | 
**unattributed_clicks** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_decay_totals_response import AmICitedDecayTotalsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDecayTotalsResponse from a JSON string
am_i_cited_decay_totals_response_instance = AmICitedDecayTotalsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedDecayTotalsResponse.to_json())

# convert the object into a dict
am_i_cited_decay_totals_response_dict = am_i_cited_decay_totals_response_instance.to_dict()
# create an instance of AmICitedDecayTotalsResponse from a dict
am_i_cited_decay_totals_response_from_dict = AmICitedDecayTotalsResponse.from_dict(am_i_cited_decay_totals_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


