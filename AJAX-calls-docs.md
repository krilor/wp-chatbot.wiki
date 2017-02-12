# AJAX calls

All ajax calls are made to the [admin-ajax.php](https://codex.wordpress.org/AJAX_in_Plugins) file. The locaion for that file is passed as a [wp_localize_script](https://developer.wordpress.org/reference/functions/wp_localize_script/) variable `ajax_url`.

AJAX type must be `post`

## wp_chatbot_converse

Callback function used for ajax requests where the user has input a some text.

### Input

Post attributes

* action - `wp_chatbot_converse` - for the php callback
* message - input message from the user. Clear text, no html.

### Output
JSON formatted text. Must allways include the application/json header info, so that it is automatically parsed in the response. Use e.g. `wp_send_json` function to print the objects.

```json
{
"response_code":"OK",
"response":[ { 
  "type" : "text",
  "message" : "Do you prefer books or TV?"
  } ],
"response_to":"saf",
"user_id":"1e28f769b695b3f996d02fbe193ee099",
"conv_id":"57e2668f96ecfde478632f1d00eda228"
}
```

* response_code - enumeration of response codes from the backend
 * `RESPONSE` - the response contains a response
 * `SILENT` - the response does not contain a response, but was processes successfully
 * `ERROR` - something went wrong in while processing the message and contacting third party API
* response - list of responses of different types. Each list item is its own object. Se below.
* response_to - the original message that is responded to
* user_id - current users unique id
* conv_id - current session/conversations unique id

#### Response types

Only a limited amount is supportet atm.

**Text** is used for plain text messages from the backend.

```json
{ 
  "type" : "text",
  "message" : "Do you prefer books or TV?"
}
```

**Error** is only used then response_code is `ERROR`. Used for error messages, and are by default printed to the console.

```json
{ 
  "type" : "error",
  "message" : "Not able to reach the external API."
}
```
