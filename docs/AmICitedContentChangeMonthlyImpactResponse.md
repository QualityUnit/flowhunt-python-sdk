# AmICitedContentChangeMonthlyImpactResponse

Complete edit-month before/after totals, independent of listed rows.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**month** | **date** |  | 
**measured** | **int** |  | [optional] [default to 0]
**clicks_gained** | **int** |  | [optional] [default to 0]
**before_clicks** | **int** |  | [optional] [default to 0]
**after_clicks** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.am_i_cited_content_change_monthly_impact_response import AmICitedContentChangeMonthlyImpactResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedContentChangeMonthlyImpactResponse from a JSON string
am_i_cited_content_change_monthly_impact_response_instance = AmICitedContentChangeMonthlyImpactResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedContentChangeMonthlyImpactResponse.to_json())

# convert the object into a dict
am_i_cited_content_change_monthly_impact_response_dict = am_i_cited_content_change_monthly_impact_response_instance.to_dict()
# create an instance of AmICitedContentChangeMonthlyImpactResponse from a dict
am_i_cited_content_change_monthly_impact_response_from_dict = AmICitedContentChangeMonthlyImpactResponse.from_dict(am_i_cited_content_change_monthly_impact_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


