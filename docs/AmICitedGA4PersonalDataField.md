# AmICitedGA4PersonalDataField

A retained field whose value is personal data.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**field_name** | **str** |  | 
**classification** | **str** |  | [optional] [default to 'personal data']

## Example

```python
from flowhunt.models.am_i_cited_ga4_personal_data_field import AmICitedGA4PersonalDataField

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4PersonalDataField from a JSON string
am_i_cited_ga4_personal_data_field_instance = AmICitedGA4PersonalDataField.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4PersonalDataField.to_json())

# convert the object into a dict
am_i_cited_ga4_personal_data_field_dict = am_i_cited_ga4_personal_data_field_instance.to_dict()
# create an instance of AmICitedGA4PersonalDataField from a dict
am_i_cited_ga4_personal_data_field_from_dict = AmICitedGA4PersonalDataField.from_dict(am_i_cited_ga4_personal_data_field_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


