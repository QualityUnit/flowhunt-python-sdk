# ContentScoreRequest

Score one page or draft for one keyword in one market.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **str** | The search query to rank for, as a searcher types it. | 
**country** | **str** | ISO 3166-1 alpha-2 market, e.g. US, SK, DE. | 
**url** | **str** | A published page to score. Send this or &#x60;html&#x60;, not both. | [optional] 
**html** | **str** | A draft to score, as HTML (plain text wrapped in &lt;p&gt; works). Send one of &#x60;url&#x60;, &#x60;html&#x60; or &#x60;article_id&#x60;. At most 2 MB. | [optional] 
**article_id** | **str** | A generated AmICited article to score as it reads now; the score is listed on the article. Send one of &#x60;url&#x60;, &#x60;html&#x60; or &#x60;article_id&#x60;. | [optional] 

## Example

```python
from flowhunt.models.content_score_request import ContentScoreRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ContentScoreRequest from a JSON string
content_score_request_instance = ContentScoreRequest.from_json(json)
# print the JSON string representation of the object
print(ContentScoreRequest.to_json())

# convert the object into a dict
content_score_request_dict = content_score_request_instance.to_dict()
# create an instance of ContentScoreRequest from a dict
content_score_request_from_dict = ContentScoreRequest.from_dict(content_score_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


