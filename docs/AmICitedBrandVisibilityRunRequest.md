# AmICitedBrandVisibilityRunRequest

Start a free AI Brand Visibility report for a website.  The website is all the tool needs — the brand name and the host are derived from it, exactly as they are when a domain is added during onboarding. A bare host, a full URL, or either with ``www.`` are all accepted.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**website** | **str** | Website URL or bare domain to report on, e.g. &#39;flowhunt.io&#39;. | 

## Example

```python
from flowhunt.models.am_i_cited_brand_visibility_run_request import AmICitedBrandVisibilityRunRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedBrandVisibilityRunRequest from a JSON string
am_i_cited_brand_visibility_run_request_instance = AmICitedBrandVisibilityRunRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedBrandVisibilityRunRequest.to_json())

# convert the object into a dict
am_i_cited_brand_visibility_run_request_dict = am_i_cited_brand_visibility_run_request_instance.to_dict()
# create an instance of AmICitedBrandVisibilityRunRequest from a dict
am_i_cited_brand_visibility_run_request_from_dict = AmICitedBrandVisibilityRunRequest.from_dict(am_i_cited_brand_visibility_run_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


