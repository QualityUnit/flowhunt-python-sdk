# IntegrationSlug

A workspace integration's wire identifier.  ``str(slug)`` and ``f\"{slug}\"`` yield the value, not ``\"IntegrationSlug.NAME\"``. Python 3.11 changed ``Enum.__str__`` for mixin enums, which silently turned every f-string of a member into a Python repr — that is how ~20 integration handlers ended up putting ``?integration=IntegrationSlug.SHOPIFY_INTEGRATION`` in their redirect URLs, and how #5637 broke the post-OAuth modal. Restoring ``str`` semantics here fixes those sites and any added later, instead of asking every caller to remember ``.value``.

## Enum

* `SHOPIFY_INTEGRATION` (value: `'shopify_integration'`)

* `SLACK_INTEGRATION` (value: `'slack_integration'`)

* `HUBSPOT_INTEGRATION` (value: `'hubspot_integration'`)

* `LIVEAGENT_INTEGRATION` (value: `'liveagent_integration'`)

* `HUBSPOT_WIDGET_INTEGRATION` (value: `'hubspot_widget_integration'`)

* `LIVECHAT_INTEGRATION` (value: `'livechat_integration'`)

* `SMARTSUPP_INTEGRATION` (value: `'smartsupp_integration'`)

* `FRESHCHAT_INTEGRATION` (value: `'freshchat_integration'`)

* `TAWK_INTEGRATION` (value: `'tawk_integration'`)

* `GOOGLE_INTEGRATION` (value: `'google_integration'`)

* `WORDPRESS_INTEGRATION` (value: `'wordpress_integration'`)

* `GMAIL_INTEGRATION` (value: `'gmail_integration'`)

* `INSTAGRAM_INTEGRATION` (value: `'instagram_integration'`)

* `TIKTOK_INTEGRATION` (value: `'tiktok_integration'`)

* `MICROSOFT_OUTLOOK_INTEGRATION` (value: `'microsoft_outlook_integration'`)

* `MICROSOFT_INTEGRATION` (value: `'microsoft_integration'`)

* `ODOO_INTEGRATION` (value: `'odoo_integration'`)

* `ATLASSIAN_TOKEN_INTEGRATION` (value: `'atlassian_token_integration'`)

* `ATLASSIAN_OAUTH_INTEGRATION` (value: `'atlassian_oauth_integration'`)

* `BIZNISWEB_INTEGRATION` (value: `'biznisweb_integration'`)

* `WOOCOMMERCE_INTEGRATION` (value: `'woocommerce_integration'`)

* `STRIPE_INTEGRATION` (value: `'stripe_integration'`)

* `PRESTASHOP_INTEGRATION` (value: `'prestashop_integration'`)

* `UPGATES_INTEGRATION` (value: `'upgates_integration'`)

* `SHOPTET_INTEGRATION` (value: `'shoptet_integration'`)

* `BITRIX24_INTEGRATION` (value: `'bitrix24_integration'`)

* `API_SPORTS_INTEGRATION` (value: `'api_sports_integration'`)

* `GITHUB_INTEGRATION` (value: `'github_integration'`)

* `POWERBI_INTEGRATION` (value: `'powerbi_integration'`)

* `BEXIO_INTEGRATION` (value: `'bexio_integration'`)

* `MAILCHIMP_INTEGRATION` (value: `'mailchimp_integration'`)

* `LINKEDIN_INTEGRATION` (value: `'linkedin_integration'`)

* `MAGENTO2_INTEGRATION` (value: `'magento2_integration'`)

* `ALPACA_INTEGRATION` (value: `'alpaca_integration'`)

* `POLYGON_INTEGRATION` (value: `'polygon_integration'`)

* `POSTAFFILIATEPRO_INTEGRATION` (value: `'postaffiliatepro_integration'`)

* `ZOHO_INTEGRATION` (value: `'zoho_integration'`)

* `TELEGRAM_INTEGRATION` (value: `'telegram_integration'`)

* `AIRTABLE_INTEGRATION` (value: `'airtable_integration'`)

* `WIX_INTEGRATION` (value: `'wix_integration'`)

* `CHAMELEOON_INTEGRATION` (value: `'chameleoon_integration'`)

* `NOTION_INTEGRATION` (value: `'notion_integration'`)

* `ABRA_INTEGRATION` (value: `'abra_integration'`)

* `ZENDESK_INTEGRATION` (value: `'zendesk_integration'`)

* `GITLAB_INTEGRATION` (value: `'gitlab_integration'`)

* `CLICKUP_INTEGRATION` (value: `'clickup_integration'`)

* `ASANA_INTEGRATION` (value: `'asana_integration'`)

* `SALESFORCE_INTEGRATION` (value: `'salesforce_integration'`)

* `FINSTAT_INTEGRATION` (value: `'finstat_integration'`)

* `VIMEO_INTEGRATION` (value: `'vimeo_integration'`)

* `PRODUCT_FRUITS_INTEGRATION` (value: `'product_fruits_integration'`)

* `FACEBOOK_ADS_INTEGRATION` (value: `'facebook_ads_integration'`)

* `KLAVIYO_INTEGRATION` (value: `'klaviyo_integration'`)

* `SMTP_MAIL_INTEGRATION` (value: `'smtp_mail_integration'`)

* `S3_INTEGRATION` (value: `'s3_integration'`)

* `OPENAI_ADS_INTEGRATION` (value: `'openai_ads_integration'`)

* `CLARITY_INTEGRATION` (value: `'clarity_integration'`)

* `BING_WEBMASTERS_INTEGRATION` (value: `'bing_webmasters_integration'`)

* `BING_ADS_INTEGRATION` (value: `'bing_ads_integration'`)

* `GOOGLE_CALENDAR_INTEGRATION` (value: `'google_calendar_integration'`)

* `GOOGLE_ADS_INTEGRATION` (value: `'google_ads_integration'`)

* `GOOGLE_DOCS_INTEGRATION` (value: `'google_docs_integration'`)

* `GOOGLE_DRIVE_INTEGRATION` (value: `'google_drive_integration'`)

* `GOOGLE_SHEETS_INTEGRATION` (value: `'google_sheets_integration'`)

* `GOOGLE_TASKS_INTEGRATION` (value: `'google_tasks_integration'`)

* `GOOGLE_MEET_INTEGRATION` (value: `'google_meet_integration'`)

* `GOOGLE_SLIDES_INTEGRATION` (value: `'google_slides_integration'`)

* `GOOGLE_SEARCH_CONSOLE_INTEGRATION` (value: `'google_search_console_integration'`)

* `GOOGLE_BIGQUERY_INTEGRATION` (value: `'google_bigquery_integration'`)

* `GOOGLE_ANALYTICS_INTEGRATION` (value: `'google_analytics_integration'`)

* `MICROSOFT_CALENDAR_INTEGRATION` (value: `'microsoft_calendar_integration'`)

* `MICROSOFT_EXCEL_INTEGRATION` (value: `'microsoft_excel_integration'`)

* `MICROSOFT_ONEDRIVE_INTEGRATION` (value: `'microsoft_onedrive_integration'`)

* `MICROSOFT_SHAREPOINT_INTEGRATION` (value: `'microsoft_sharepoint_integration'`)

* `MICROSOFT_ONENOTE_INTEGRATION` (value: `'microsoft_onenote_integration'`)

* `MICROSOFT_TODO_INTEGRATION` (value: `'microsoft_todo_integration'`)

* `MICROSOFT_PLANNER_INTEGRATION` (value: `'microsoft_planner_integration'`)

* `MICROSOFT_OUTLOOK_CONTACTS_INTEGRATION` (value: `'microsoft_outlook_contacts_integration'`)

* `MICROSOFT_TEAMS_INTEGRATION` (value: `'microsoft_teams_integration'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


