# AmICitedDecaySplitResponse

One half of the site's change, decomposed on its own.  Losses and gains are reported apart because netting them hides both: a site that is flat overall while 40,000 position-driven losses cancel 40,000 demand-driven gains is not a flat site.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**delta_clicks** | **int** |  | 
**demand** | **float** |  | 
**position** | **float** |  | 
**ctr** | **float** |  | 
**unsplit_rate** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_decay_split_response import AmICitedDecaySplitResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDecaySplitResponse from a JSON string
am_i_cited_decay_split_response_instance = AmICitedDecaySplitResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedDecaySplitResponse.to_json())

# convert the object into a dict
am_i_cited_decay_split_response_dict = am_i_cited_decay_split_response_instance.to_dict()
# create an instance of AmICitedDecaySplitResponse from a dict
am_i_cited_decay_split_response_from_dict = AmICitedDecaySplitResponse.from_dict(am_i_cited_decay_split_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


