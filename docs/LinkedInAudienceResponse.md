# LinkedInAudienceResponse

Carry one selected LinkedIn audience pivot.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] 
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**pivot** | **str** |  | 
**rows** | [**List[LinkedInAudienceRowResponse]**](LinkedInAudienceRowResponse.md) |  | 
**totals** | [**LinkedInAudienceTotalsResponse**](LinkedInAudienceTotalsResponse.md) |  | 
**cost_note** | **str** |  | 

## Example

```python
from flowhunt.models.linked_in_audience_response import LinkedInAudienceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInAudienceResponse from a JSON string
linked_in_audience_response_instance = LinkedInAudienceResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInAudienceResponse.to_json())

# convert the object into a dict
linked_in_audience_response_dict = linked_in_audience_response_instance.to_dict()
# create an instance of LinkedInAudienceResponse from a dict
linked_in_audience_response_from_dict = LinkedInAudienceResponse.from_dict(linked_in_audience_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


