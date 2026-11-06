# LinkedInAudienceTotalsResponse

Sum the segments of one pivot; no conversion value on member pivots.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**link_clicks** | **int** |  | 
**conversions** | **float** |  | 
**leads** | **int** |  | 
**ctr** | **float** |  | 
**cpc_micros** | **float** |  | 
**cpa_micros** | **float** |  | 

## Example

```python
from flowhunt.models.linked_in_audience_totals_response import LinkedInAudienceTotalsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInAudienceTotalsResponse from a JSON string
linked_in_audience_totals_response_instance = LinkedInAudienceTotalsResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInAudienceTotalsResponse.to_json())

# convert the object into a dict
linked_in_audience_totals_response_dict = linked_in_audience_totals_response_instance.to_dict()
# create an instance of LinkedInAudienceTotalsResponse from a dict
linked_in_audience_totals_response_from_dict = LinkedInAudienceTotalsResponse.from_dict(linked_in_audience_totals_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


