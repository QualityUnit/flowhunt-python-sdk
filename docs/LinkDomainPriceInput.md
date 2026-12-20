# LinkDomainPriceInput

What a partner asks for one link on an offered domain (#11375).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **float** | Price of one link; 0 is free | 
**currency** | **str** | ISO 4217 code, e.g. EUR | 

## Example

```python
from flowhunt.models.link_domain_price_input import LinkDomainPriceInput

# TODO update the JSON string below
json = "{}"
# create an instance of LinkDomainPriceInput from a JSON string
link_domain_price_input_instance = LinkDomainPriceInput.from_json(json)
# print the JSON string representation of the object
print(LinkDomainPriceInput.to_json())

# convert the object into a dict
link_domain_price_input_dict = link_domain_price_input_instance.to_dict()
# create an instance of LinkDomainPriceInput from a dict
link_domain_price_input_from_dict = LinkDomainPriceInput.from_dict(link_domain_price_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


