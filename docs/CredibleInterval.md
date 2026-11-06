# CredibleInterval

Posterior mean, median, and central 90 percent credible interval.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mean** | **float** |  | 
**median** | **float** |  | 
**lower** | **float** |  | 
**upper** | **float** |  | 

## Example

```python
from flowhunt.models.credible_interval import CredibleInterval

# TODO update the JSON string below
json = "{}"
# create an instance of CredibleInterval from a JSON string
credible_interval_instance = CredibleInterval.from_json(json)
# print the JSON string representation of the object
print(CredibleInterval.to_json())

# convert the object into a dict
credible_interval_dict = credible_interval_instance.to_dict()
# create an instance of CredibleInterval from a dict
credible_interval_from_dict = CredibleInterval.from_dict(credible_interval_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


