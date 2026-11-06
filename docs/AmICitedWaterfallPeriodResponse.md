# AmICitedWaterfallPeriodResponse

One side of the comparison: its window, its totals and what it covers.  ``first_date`` / ``last_date`` are the dates warehouse rows actually cover, so the warnings above can name the date the data stops at rather than only that it does. Both are null for a period with no rows.  ``days_with_data`` is deliberately absent: it exists to decide :class:`WaterfallWarning`, which is the answer, and a coverage count with no reader is a field that drifts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | **date** |  | 
**end** | **date** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**first_date** | **date** |  | [optional] 
**last_date** | **date** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_waterfall_period_response import AmICitedWaterfallPeriodResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedWaterfallPeriodResponse from a JSON string
am_i_cited_waterfall_period_response_instance = AmICitedWaterfallPeriodResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedWaterfallPeriodResponse.to_json())

# convert the object into a dict
am_i_cited_waterfall_period_response_dict = am_i_cited_waterfall_period_response_instance.to_dict()
# create an instance of AmICitedWaterfallPeriodResponse from a dict
am_i_cited_waterfall_period_response_from_dict = AmICitedWaterfallPeriodResponse.from_dict(am_i_cited_waterfall_period_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


