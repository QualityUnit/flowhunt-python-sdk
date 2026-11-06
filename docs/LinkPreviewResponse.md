# LinkPreviewResponse

What the rules would write on one page, computed on demand and not stored.  `matches` is empty for several different reasons, which the other fields tell apart: the fetch failed (`error`), the response was not a 200 (`status_code`), the URL is a PDF or an image rather than a page and so has no words to match (`is_html`, `content_type`), it falls outside the domain's scope patterns (`in_scope`), or no rule matched its words. `can_apply` is false when the domain has no connected shop, in which case these matches are advice a person places by hand and no apply run will write them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**final_url** | **str** |  | 
**status_code** | **int** |  | [optional] 
**error** | **str** |  | [optional] 
**content_type** | **str** |  | [optional] 
**is_html** | **bool** |  | [optional] [default to False]
**language** | **str** |  | [optional] 
**in_scope** | **bool** |  | [optional] [default to True]
**can_apply** | **bool** |  | [optional] [default to False]
**matches** | [**List[LinkPreviewMatchSchema]**](LinkPreviewMatchSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.link_preview_response import LinkPreviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkPreviewResponse from a JSON string
link_preview_response_instance = LinkPreviewResponse.from_json(json)
# print the JSON string representation of the object
print(LinkPreviewResponse.to_json())

# convert the object into a dict
link_preview_response_dict = link_preview_response_instance.to_dict()
# create an instance of LinkPreviewResponse from a dict
link_preview_response_from_dict = LinkPreviewResponse.from_dict(link_preview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


