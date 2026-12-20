# AmICitedArticleGenerateRequest

Request body to generate an AmICited article from a domain's prompts.  The article is drafted from the domain's tracked AmICited prompts; the selected settings here are snapshotted into the article's ``generation_settings`` JSON.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** | AmICited domain ID | 
**content_type** | **str** | Content-shape label (e.g. &#39;blog&#39;, &#39;listicle&#39;, &#39;comparison&#39;) | [optional] [default to 'blog']
**language** | **str** | Output language as an ISO code (e.g. &#39;en&#39;, &#39;pt-br&#39;) | [optional] [default to 'en']
**prompt_ids** | **List[str]** | Tracked prompt IDs the article is generated from (1-5) | 
**tag_id** | **str** | Optional workspace tag (category) for the article | [optional] 
**custom_instructions** | **str** | Free-text instruction prepended to the AI agent flow input (max 1000 chars) | [optional] 
**flow_id** | **str** | Workspace flow ID to use as the generation flow. Required when content_type &#x3D;&#x3D; &#39;custom&#39;; ignored otherwise. | [optional] 
**post_type_id** | **str** | Brand Book section id (kind post_types) to write. Required when content_type &#x3D;&#x3D; &#39;post_type&#39;; ignored otherwise. | [optional] 
**content_score_id** | **str** | A finished content score on this domain whose report the AI agent writes from: its fixes, missing terms and sections, and questions. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_article_generate_request import AmICitedArticleGenerateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedArticleGenerateRequest from a JSON string
am_i_cited_article_generate_request_instance = AmICitedArticleGenerateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedArticleGenerateRequest.to_json())

# convert the object into a dict
am_i_cited_article_generate_request_dict = am_i_cited_article_generate_request_instance.to_dict()
# create an instance of AmICitedArticleGenerateRequest from a dict
am_i_cited_article_generate_request_from_dict = AmICitedArticleGenerateRequest.from_dict(am_i_cited_article_generate_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


