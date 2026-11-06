# AmICitedLlmsTxtRunRequest

Start a free llms.txt generation for a site.  Either a domain or a sitemap URL: the flow loads ``robots.txt`` to find the sitemap when it is only given a host.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | **str** | Domain or sitemap.xml URL to build an llms.txt from, e.g. &#39;flowhunt.io&#39; or &#39;https://flowhunt.io/sitemap.xml&#39;. | 

## Example

```python
from flowhunt.models.am_i_cited_llms_txt_run_request import AmICitedLlmsTxtRunRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedLlmsTxtRunRequest from a JSON string
am_i_cited_llms_txt_run_request_instance = AmICitedLlmsTxtRunRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedLlmsTxtRunRequest.to_json())

# convert the object into a dict
am_i_cited_llms_txt_run_request_dict = am_i_cited_llms_txt_run_request_instance.to_dict()
# create an instance of AmICitedLlmsTxtRunRequest from a dict
am_i_cited_llms_txt_run_request_from_dict = AmICitedLlmsTxtRunRequest.from_dict(am_i_cited_llms_txt_run_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


