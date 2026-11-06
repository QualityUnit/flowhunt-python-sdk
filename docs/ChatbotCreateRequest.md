# ChatbotCreateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**description** | **str** |  | [optional] 
**flow_id** | **str** | Chatbot Agent ID | [optional] 
**status** | [**ChatbotStatus**](ChatbotStatus.md) |  | 
**url_suffix** | **str** |  | [optional] 
**theme** | **str** |  | [optional] 
**max_window_size** | **str** |  | [optional] 
**max_window_height** | **str** |  | [optional] 
**msg_rpm** | **int** | Rate limit number of message per hour | [optional] 
**msg_ip_rpm** | **int** | Rate limit number of message per hour from the same IP | [optional] 
**ratelimit_msg** | **str** | Custom message to display when rate limit is exceeded | [optional] 
**chatbot_description** | **str** | A description of the chatbot | [optional] 
**show_chatbot_header** | **bool** | Whether to show the chatbot header | [optional] [default to True]
**chat_bubble_bg_color** | **str** | Background color of chat bubble in hexadecimal | [optional] 
**chat_bubble_icon_color** | **str** | Icon color of chat bubble in hexadecimal | [optional] 
**primary_color** | **str** | Primary color for global theme in hexadecimal | [optional] 
**text_color** | **str** | Text color for global theme in hexadecimal | [optional] 
**chat_bubble_img_url** | **str** | URL to load the chat bubble image | [optional] 
**chatbot_theme** | **str** | Chatbot theme (light or dark) | [optional] 
**chatbot_position** | **str** | Chatbot position (BR, BL, TR, TL) | [optional] [default to 'BR']
**text_direction** | **str** | Text direction (A&#x3D;Auto, L&#x3D;LTR, R&#x3D;RTL) | [optional] [default to 'A']
**message_placeholder** | **str** | Placeholder text for message input | [optional] 
**chatbot_header_text** | **str** | Text displayed in chatbot header | [optional] 
**chatbot_header_logo_url** | **str** | URL for the chatbot header logo | [optional] 
**assistant_avatar_image_url** | **str** | URL for the assistant avatar image | [optional] 
**remove_branding** | **bool** | Whether to remove FlowHunt branding from the chatbot | [optional] [default to False]
**chatbot_style** | **str** | Chatbot style (default or custom) | [optional] 
**search_button_text** | **str** | Label of the commerceSearch Ask AI button (null &#x3D; &#39;Ask AI&#39;) | [optional] 
**search_input_placeholder** | **str** | Placeholder of the commerceSearch input (null &#x3D; &#39;Search products&#39;) | [optional] 
**search_button_inside_input** | **bool** | Render the commerceSearch Ask AI button inside the search field | [optional] 
**search_input_border_color** | **str** | commerceSearch input border color | [optional] 
**search_input_background_color** | **str** | commerceSearch input background color | [optional] 
**search_input_text_color** | **str** | commerceSearch input text color | [optional] 
**search_input_border_radius** | **int** | commerceSearch input and button corner radius in pixels | [optional] 
**search_button_background_color** | **str** | commerceSearch Ask AI button background color (null &#x3D; brand gradient) | [optional] 
**search_button_text_color** | **str** | commerceSearch Ask AI button text color | [optional] 
**search_sample_queries** | **List[str]** | Prompts the commerceSearch AI Mode offers (null &#x3D; defaults) | [optional] 
**session_message_history** | **bool** | Session message history | [optional] 
**show_embed_close_button** | **bool** | Whether to show a close button in the embedded chatbot header | [optional] [default to False]
**chatbot_bubble_size** | **int** | Chatbot bubble size | [optional] 
**message_header_logo_url** | **str** | URL for the message header logo | [optional] 
**popup_messages** | **List[str]** | List of popup markdown messages | [optional] 
**popup_messages_delay** | **int** | Delay in seconds before showing popup messages | [optional] 
**language** | **str** | Language code for chatbot UI and loading indicators (ISO 639-1) | [optional] [default to 'en']
**max_input_characters** | **int** | Maximum number of characters allowed in a single chat message input (null &#x3D; unlimited) | [optional] 

## Example

```python
from flowhunt.models.chatbot_create_request import ChatbotCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatbotCreateRequest from a JSON string
chatbot_create_request_instance = ChatbotCreateRequest.from_json(json)
# print the JSON string representation of the object
print(ChatbotCreateRequest.to_json())

# convert the object into a dict
chatbot_create_request_dict = chatbot_create_request_instance.to_dict()
# create an instance of ChatbotCreateRequest from a dict
chatbot_create_request_from_dict = ChatbotCreateRequest.from_dict(chatbot_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


