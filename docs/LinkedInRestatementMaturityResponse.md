# LinkedInRestatementMaturityResponse

Carry one observed conversion maturity lag.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lag_days** | **int** |  | 
**dates** | **int** |  | 
**median_share_of_final** | **float** |  | 

## Example

```python
from flowhunt.models.linked_in_restatement_maturity_response import LinkedInRestatementMaturityResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInRestatementMaturityResponse from a JSON string
linked_in_restatement_maturity_response_instance = LinkedInRestatementMaturityResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInRestatementMaturityResponse.to_json())

# convert the object into a dict
linked_in_restatement_maturity_response_dict = linked_in_restatement_maturity_response_instance.to_dict()
# create an instance of LinkedInRestatementMaturityResponse from a dict
linked_in_restatement_maturity_response_from_dict = LinkedInRestatementMaturityResponse.from_dict(linked_in_restatement_maturity_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


