# AmICitedEshopDataAssertion

One warehouse check and the action to take when it fails.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | 
**label** | **str** |  | 
**status** | **str** |  | 
**observed_value** | **int** |  | 
**expected_value** | **int** |  | 
**unit** | **str** |  | 
**observation_count** | **int** |  | 
**not_enough_reason** | **str** |  | 
**failure_action** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_data_assertion import AmICitedEshopDataAssertion

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopDataAssertion from a JSON string
am_i_cited_eshop_data_assertion_instance = AmICitedEshopDataAssertion.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopDataAssertion.to_json())

# convert the object into a dict
am_i_cited_eshop_data_assertion_dict = am_i_cited_eshop_data_assertion_instance.to_dict()
# create an instance of AmICitedEshopDataAssertion from a dict
am_i_cited_eshop_data_assertion_from_dict = AmICitedEshopDataAssertion.from_dict(am_i_cited_eshop_data_assertion_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


