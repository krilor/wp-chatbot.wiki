The WP Chatbot settings page slug is `wp-chatbot-options` and is located under "Settings" as "WP Chatbot".

The settings page is sectioned using tabs and sections. Tabs and sections has its own unique slug, but is prepended by `wp-chatbot-option/section-`.

## General rules

1. The setting page has multiple tabs
2. Each tab has its own own unique "page" slug, `wp-chatbot-options-[tabslug]`
3. One tab can have multiple sections with slug `wp-chatbot-section-[sectionslug]`
4. One section should have its own setting `wp-chatbot-options-[sectionslug]`
5. Each section has multiple fields.
6. `$page` param for `add_settings_section/field` and `$option_group` for `register_setting` must be `wp-chatbot-options-[tabslug]`

## Adding a tab with setting

1. Append a key => value pair to using `wp-chatbot-options-tabs' filter.
2. Add a section and field with $page param as describe above.
