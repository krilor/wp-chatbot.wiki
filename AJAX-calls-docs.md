# AJAX calls

All ajax calls are made to the [admin-ajax.php](https://codex.wordpress.org/AJAX_in_Plugins) file. The locaion for that file is passed as a [wp_localize_script](https://developer.wordpress.org/reference/functions/wp_localize_script/) variable `ajax_url`.

AJAX type must be `post`

## wp_chatbot_converse

Callback function used for ajax requests where the user has input a some text.

### Input

Post attributes

* action - 'wp_chatbot_converse' - for the php callback
* message - input message from the user. Clear text, no html.

### Output
JSON formatted text
```json
{
"response_code":"OK",
"response":["Do you prefer books or TV?"],
"response_to":"saf",
"user_id":"1e28f769b695b3f996d02fbe193ee099",
"conv_id":"57e2668f96ecfde478632f1d00eda228"
}
```

* response_code
* * test
* * test
