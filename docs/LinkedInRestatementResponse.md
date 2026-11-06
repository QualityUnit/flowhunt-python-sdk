# LinkedInRestatementResponse

Carry LinkedIn import restatement and maturity analysis.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] 
**availability_reason** | **str** |  | 
**currency_code** | **str** |  | 
**days** | [**List[LinkedInRestatementDayResponse]**](LinkedInRestatementDayResponse.md) |  | 
**maturity** | [**List[LinkedInRestatementMaturityResponse]**](LinkedInRestatementMaturityResponse.md) |  | 
**settle_after_days** | **int** |  | 

## Example

```python
from flowhunt.models.linked_in_restatement_response import LinkedInRestatementResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInRestatementResponse from a JSON string
linked_in_restatement_response_instance = LinkedInRestatementResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInRestatementResponse.to_json())

# convert the object into a dict
linked_in_restatement_response_dict = linked_in_restatement_response_instance.to_dict()
# create an instance of LinkedInRestatementResponse from a dict
linked_in_restatement_response_from_dict = LinkedInRestatementResponse.from_dict(linked_in_restatement_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


