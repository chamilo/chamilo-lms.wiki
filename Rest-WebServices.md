# REST Web Services

This is a non-exhaustive list of available web services using the REST protocol. If you want the exact list, check the
main/webservices/api/v2.php script. Constants of the Rest class are defined in the class itself at
main/inc/lib/webservices/Rest.php

## Naming convention

- All service names are split in "lower camelcase", like so: "get_user_api_key
- All service names must include an action name (get/add/delete/authenticate/..)
- All getters start with "get_"
- All setters (addition) start with "add_" or "update_". Exceptions below were created before this convention was established
- All deleters start with "delete_"

## Calling procedure

You are expected to format your requests using JSON encode on a hash (called 'hash') containing the following array of
parameters at a minimum:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>The service function you are calling</td>
	</tr>
	<tr>
		<td>username</td>
		<td>The username of the user, as defined by Chamilo</td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>A secret key specific to that user (the first time, you must generate this key by calling the "authenticate" action with a username and a *password*</td>
	</tr>
	<tr>
		<td>course</td>
		<td>(optional) The internal ID of the course</td>
	</tr>
	<tr>
		<td>session</td>
		<td>(optional) The internal ID of the session</td>
	</tr>
	<tr>
		<td>
            <i>other</i></td>
		<td>Whatever that specific action requires as additional parameter</td>
	</tr>
</table>

Let it be noted, however, that additional parameters are usually sent directly as POST parameters rather than inside the
REQUEST['hash']. We indicate below whenever a parameter has to be sent specifically through a particular HTTP method.

## Responses

Responses are sent in a JSON encoded array (with the PHP option "JSON_PRETTY_PRINT"). If an error occured, the array
will generally contain an 'error' entry set to true, and a 'message' entry containing the error message (not an error
code) sent in the default platform language. If the call could be processed without error, then a 'data' entry
containing another array of data is returned.

### Security & fitering

Data coming from the Chamilo database is always provided exempt of SQL injections.
However, Chamilo filters JS-type attacks only during HTML output. This means that data collected through Web Services might include JS hacks like XSS, CSRF, etc. You are responsible of filtering data coming from our web service and getting into your system, depending on the output medium (if outputting through HTML in a browser, please filter agains XSS, CSRF, and other browser-affecting hacks as necessary).
 
### Notes on usernames

From 1.11.20 onward, you can enable the configuration setting `webservice_return_user_field` which will allow you to specify which extra field of the user you would like to return instead of its real username.

## Experimental services

Some services have been marked as experimental. These work, but we don't recommend their use as their name and some of
their parameters might still change in the future (to improve understandability and/or security).

# Existing web services

## Table of contents

* Mandatory
  * [[authenticate|Rest-WebServices#authenticate]]
* User-related
  * [[check_conditional_login|Rest-WebServices#check_conditional_login]]
  * [[delete_user|Rest-WebServices#delete_user]]
  * [[delete_user_message|Rest-WebServices#delete_user_message]]
  * [[get_count_new_messages|Rest-WebServices#get_count_new_messages]]
  * [[get_legal_conditions|Rest-WebServices#get_legal_conditions]]
  * [[get_user_api_key|Rest-WebServices#get_user_api_key]]
  * [[get_user_last_connexion|Rest-WebServices#get_user_last_connexion]]
  * [[get_user_total_connexion_time|Rest-WebServices#get_user_total_connexion_time]]
  * [[get_user_progress_and_time_in_session|Rest-WebServices#get_user_progress_and_time_in_session]]
  * [[get_users|Rest-WebServices#get_users]]
  * [[get_user_info_from_username|Rest-WebServices#get_user_info_from_username]]
  * [[get_users_api_keys|Rest-WebServices#get_users_api_keys]]
  * [[logout|Rest-WebServices#logout]]
  * [[message_users|Rest-WebServices#message_users]]
  * [[save_user|Rest-WebServices#save_user]]
  * [[save_user_get_apikey|Rest-WebServices#save_user_get_apikey]]
  * [[save_user_json|Rest-WebServices#save_user_json]]
  * [[save_user_message|Rest-WebServices#save_user_message]]
  * [[set_message_read|Rest-WebServices#set_message_read]]
  * [[subscribe_user_to_course|Rest-WebServices#subscribe_user_to_course]]
  * [[subscribe_user_to_course_password|Rest-WebServices#subscribe_user_to_course_password]]
  * [[unsubscribe_user_from_course|Rest-WebServices#unsubscribe_user_from_course]]
  * [[update_condition_accepted|Rest-WebServices#update_condition_accepted]]
  * [[update_user_apikey|Rest-WebServices#update_user_apikey]]
  * [[update_user_from_username|Rest-WebServices#update_user_from_username]]
  * [[update_user_pause_training|Rest-WebServices#update_user_pause_training]]
  * [[user_message_read|Rest-WebServices#user_message_read]]
  * [[user_message_unread|Rest-WebServices#user_message_unread]]
  * [[user_messages|Rest-WebServices#user_messages]]
  * [[user_messages_received|Rest-WebServices#user_messages_received]]
  * [[user_messages_sent|Rest-WebServices#user_messages_sent]]
  * [[user_courses|Rest-WebServices#user_courses]]
  * [[user_courses_by_dates|Rest-WebServices#user_courses_by_dates]]
  * [[user_profile|Rest-WebServices#user_profile]]
  * [[username_exist|Rest-WebServices#username_exist]]
  * [[users_profiles_by_extra_field|Rest-WebServices#users_profiles_by_extra_field]]
  * [[view_message|Rest-WebServices#view_message]]
  * [[view_user_profile|Rest-WebServices#view_user_profile]]
* Content-related
  * [[course_agenda|Rest-WebServices#course_agenda]]
  * [[course_announcement|Rest-WebServices#course_announcement]]
  * [[course_announcements|Rest-WebServices#course_announcements]]
  * [[course_descriptions|Rest-WebServices#course_descriptions]]
  * [[course_documents|Rest-WebServices#course_documents]]
  * [[course_exercises|Rest-WebServices#course_exercises]]
  * [[course_forumcategories|Rest-WebServices#course_forumcategories]]
  * [[course_forum|Rest-WebServices#course_forum]]
  * [[course_forumthread|Rest-WebServices#course_forumthread]]
  * [[course_gradebook|Rest-WebServices#course_gradebook]]
  * [[course_learnpaths|Rest-WebServices#course_learnpaths]]
  * [[course_learnpath|Rest-WebServices#course_learnpath]]
  * [[course_links|Rest-WebServices#course_links]]
  * [[course_lp_progress|Rest-WebServices#course_lp_progress]]
  * [[course_notebooks|Rest-WebServices#course_notebooks]]
  * [[course_works|Rest-WebServices#course_works]]
  * [[delete_work_corrections|Rest-WebServices#delete_work_corrections]]
  * [[delete_work_student_item|Rest-WebServices#delete_work_student_item]]
  * [[download_forum_attachment|Rest-WebServices#download_forum_attachment]]
  * [[download_work|Rest-WebServices#download_work]]
  * [[download_work_comment_attachment|Rest-WebServices#download_work_comment_attachment]]
  * [[download_work_folder|Rest-WebServices#download_work_folder]]
  * [[get_course_quiz_mdl_compat|Rest-WebServices#get_course_quiz_mdl_compat]]
  * [[get_test_average_results_list|Rest-WebServices#get_test_average_results_list]]
  * [[get_test_updates_list|Rest-WebServices#get_test_updates_list]]
  * [[get_work_list|Rest-WebServices#get_work_list]]
  * [[get_work_student_list|Rest-WebServices#get_work_student_list]]
  * [[get_work_students_without_publications|Rest-WebServices#get_work_students_without_publications]]
  * [[get_work_users|Rest-WebServices#get_work_users]]
  * [[put_course_work_visibility|Rest-WebServices#put_course_work_visibility]]
  * [[save_course_notebook|Rest-WebServices#save_course_notebook]]
  * [[save_forum_post|Rest-WebServices#save_forum_post]]
  * [[save_forum_thread|Rest-WebServices#save_forum_thread]]
  * [[set_thread_notify|Rest-WebServices#set_thread_notify]]
  * [[view_course_home|Rest-WebServices#view_course_home]]
  * [[view_document_in_frame|Rest-WebServices#view_document_in_frame]]
  * [[view_quiz_tool|Rest-WebServices#view_quiz_tool]]
  * [[view_survey_tool|Rest-WebServices#view_survey_tool]]
* Course-related
  * [[course_details_by_code|Rest-WebServices#course_details_by_code]]
  * [[course_info|Rest-WebServices#course_info]]
  * [[courses_details_by_extra_field|Rest-WebServices#courses_details_by_extra_field]]
  * [[delete_course|Rest-WebServices#delete_course]]
  * [[get_courses|Rest-WebServices#get_courses]]
  * [[get_courses_from_extra_field|Rest-WebServices#get_courses_from_extra_field]]
  * [[get_users_subscribed_to_course|Rest-WebServices#get_users_subscribed_to_course]]
  * [[save_course|Rest-WebServices#save_course]]
  * [[update_course|Rest-WebServices#update_course]]
  * [[view_my_courses|Rest-WebServices#view_my_courses]]
* Session-related
  * [[add_courses_session|Rest-WebServices#add_courses_session]]
  * [[add_session_course_coaches|Rest-WebServices#add_session_course_coaches]]
  * [[create_session_from_model|Rest-WebServices#create_session_from_model]]
  * [[delete_session|Rest-WebServices#delete_session]]
  * [[get_session_from_extra_field|Rest-WebServices#get_session_from_extra_field]]
  * [[get_session_info|Rest-WebServices#get_session_info]]
  * [[get_session_info_from_extra_field|Rest-WebServices#get_session_info_from_extra_field]]
  * [[get_sessions|Rest-WebServices#get_sessions]]
  * [[get_course_sessions|Rest-WebServices#get_course_sessions]]
  * [[get_users_subscribed_to_session|Rest-WebServices#get_users_subscribed_to_session]]
  * [[save_session|Rest-WebServices#save_session]]
  * [[subscribe_course_to_session_from_extra_field|Rest-WebServices#subscribe_course_to_session_from_extra_field]]
  * [[subscribe_user_to_session_from_extra_field|Rest-WebServices#subscribe_user_to_session_from_extra_field]]
  * [[subscribe_user_to_session_from_username|Rest-WebServices#subscribe_user_to_session_from_username]]
  * [[subscribe_users_to_session / add_users_session|Rest-WebServices#subscribe_users_to_session]]
  * [[unsubscribe_users_from_session|Rest-WebServices#unsubscribe_users_from_session]]
  * [[update_session|Rest-WebServices#update_session]]
  * [[update_session_from_extra_field|Rest-WebServices#update_session_from_extra_field]]
  * [[user_sessions|Rest-WebServices#user_sessions]]
* Usergroup-related (social groups, classes)
  * [[get_groups|Rest-WebServices#get_groups]] to get a list of all groups
  * [[group_exists|Rest-WebServices#group_exists]] to check whether a group name already exists
  * [[add_group|Rest-WebServices#add_group]] to create a new group
  * [[delete_group|Rest-WebServices#delete_group]] to delete an existing group
  * [[get_group_sub_users|Rest-WebServices#get_group_sub_users]] to get the users in a group
  * [[get_group_sub_courses|Rest-WebServices#get_group_sub_courses]] to get the courses a group is subscribed to
  * [[get_group_sub_sessions|Rest-WebServices#get_group_sub_sessions]] to get the sessions a group is subscribed to
  * [[get_user_sub_group|Rest-WebServices#get_user_sub_group]] to get the groups of the given user
  * [[add_group_sub_user|Rest-WebServices#add_group_sub_user]] to subscribe a user to a group
  * [[add_group_sub_course|Rest-WebServices#add_group_sub_course]] to subscribe a group to a course
  * [[add_group_sub_session|Rest-WebServices#add_group_sub_session]] to subscribe a group to a session
  * [[delete_group_sub_user|Rest-WebServices#delete_group_sub_user]] to unsubscribe a user from a group
  * [[delete_group_sub_course|Rest-WebServices#delete_group_sub_course]] to unsubscribe a group from a course
  * [[delete_group_sub_session|Rest-WebServices#delete_group_sub_session]] to unsubscribe a group from a session
* Miscellaneous
  * [[add_campus|Rest-WebServices#add_campus]]
  * [[delete_campus|Rest-WebServices#delete_campus]]
  * [[edit_campus|Rest-WebServices#edit_campus]]
  * [[gcm_id|Rest-WebServices#gcm_id]]
  * [[get_audit_items|Rest-WebServices#get_audit_items]]

## authenticate

This is the first service to be called when using Chamilo REST Web Services, as you need an api_key for the other
services. Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>authenticate</td>
	</tr>
	<tr>
		<td>username</td>
		<td>The username of the user launching the service (whom has the necessary permissions). Usually, that's you, i.e. <i>jperry</i></td>
	</tr>
	<tr>
		<td>password</td>
		<td>Your password</td>
	</tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>url</td>
		<td>The official URL of the Chamilo installation, just in case (for subsequent calls)</td>
	</tr>
	<tr>
		<td>apiKey</td>
		<td>The API key you will need for later calls. We're sorry we didn't name it api_key. It should have been.</td>
	</tr>
	<tr>
		<td>gcmSenderId</td>
		<td>For mobile app notifications. Ignore if not on a mobile app.</td>
	</tr>
</table>

```json
{
  "error": false,
  "data": {
    "url": "http://YOURCHAMILO/",
    "apiKey": "{api_key}",
    "gcmSenderId": null
  }
}
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=authenticate' \
--form 'username={USERNAME}' \
--form 'password={PASSWORD}'
```

Code example in PHP:

```php
<?php

/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL='https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername='USERNAME';
$webservicePassword='PASSWORD';

/**
 * Make a request to get the API key for admin user.
 *
 * @throws Exception
 *
 * @return string
 */
function authenticate() {
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : ' . $response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : ' . $jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

$apiKey = authenticate();
echo 'user API Key: '.$apiKey;

```

## check_conditional_login

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## delete_user

Delete a user and all results related to this user. Very dangerous service to use!

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>delete_user</td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>user_id</td><td>Internal user_id</td></tr>
</table>

## delete_user_message

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## get_count_new_messages

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## get_legal_conditions

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## get_user_api_key

Get the api key for a specific user.
It requires to be enabled by a configuration setting in `configuration.php` file.
```php
$_configuration['webservice_enable_adminonly_api'] = true;
```

**Request:**

| Key      | Value                                                         |
|:---------|:--------------------------------------------------------------|
| username | _Your username, i.e. `jperry`_                                |
| api_key  | _The apiKey you received from the call to authenticate._      |
| action   | `get_user_api_key`                                            |
| user     | _The user username to get the api key for._                   |
| force    | _(Optional) Force generation of apiKey when user has no one._ |

```
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?api_key={API_KEY}&username={USERNAME}&action=get_user_api_key&user=fapple'
```

**Successful response:**

|  Key  | Value                 | 
|:-----:|:----------------------|
| error | `false`               |
| data  | _An array of results_ |

|   Key    | Value               |
|:--------:|:--------------------|
|    id    | _The user id_       |
| username | _The user username_ |
| api_key  | _The user api key_  |

Example
```json
{
    "error": false,
    "data": {
        "id": "6",
        "username": "fapple",
        "api_key": "fe5be67b12345671d9a0da9af6f4fcd5"
    }
}
```

## get_user_info_from_username

Get information about a user given by username. Include (visible-to-self) extra fields if the request is made by a account with teacher role.
Available in 1.11 from v1.11.30.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>get_user_info_from_username</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>loginname (POST)</td><td>Required: username of the user you want info on.</td></tr>
</table>

cURL example:
```bash
curl --location --request POST 'http://{YOUR_CHAMILO}/main/webservices/api/v2.php' \
  --form 'api_key={USER_API_KEY}' \
  --form 'username={USERNAME}' \
  --form 'action=get_user_info_from_username' \
  --form 'loginname=amartin'
```
```json
{
    "error": false,
    "data": {
        "id": 46,
        "firstname": "Angel",
        "lastname": "Martin",
        "email": "amartin@example.com",
        "username": "amartin",
        "active": "1",
        "extra": [
            {
                "variable": "skype",
                "display_text": "Skype",
                "value": "amartin"
            },
            {
                "variable": "linkedin_url",
                "display_text": "LinkedInUrl",
                "value": ""
            }
        ]
    }
}
```

## get_user_last_connexion

Get the last connexion date for a specific user.

**Request:**

| Key      | Value                                                               |
|:---------|:--------------------------------------------------------------------|
| username | _Your username, i.e. `jperry`_                                      |
| api_key  | _The apiKey you received from the call to authenticate._            |
| action   | `get_user_last_connexion`                                           |
| user     | _The user username to get the last connexion date for._             |

```
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?api_key={API_KEY}&username={USERNAME}&action=get_user_last_connexion&user=fapple'
```

**Successful response:**

|  Key  | Value                 | 
|:-----:|:----------------------|
| error | `false`               |
| data  | _An array of results_ |

|   Key    | Value               |
|:--------:|:--------------------|
|    id    | _The user id_       |
| username | _The user username_ |
| last_connexion_date  | _The user last connexion date_ |

Example
```json
{
    "error": false,
    "data": {
        "id": "6",
        "username": "fapple",
        "last_connexion_date": "Mon 02 april 2021"
    }
}
```

## get_user_progress_and_time_in_session

Get the average progress and time spent in all the courses on a specific session for a specific user.
Only available since version 1.11.30

**Request:**

| Key         | Value                                                         |
|:------------|:--------------------------------------------------------------|
| username    | _Your username, i.e. `jperry`_                                |
| api_key     | _The apiKey you received from the call to authenticate._      |
| action      | `get_user_progress_and_time_in_session`                       |
| user_id     | _The user's user_id to get the progress and time for._        |
| session_id  | _The session's id for whoch to get the progress and time._    |

```
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?api_key={API_KEY}&username={USERNAME}&action=get_user_progress_and_time_in_session&user_id=61&session_id=56'
```

**Successful response:**

|  Key  | Value                 | 
|:-----:|:----------------------|
| error | `false`               |
| data  | _An array of results_ |

|   Key    | Value               |
|:--------:|:--------------------|
| userAverageCoursesTime | _The average time spent by the user_ |
| userAverageProgress | _The average progress of the user_ |

Example
```json
{
    "error": false,
    "data": {
        "userAverageCoursesTime": 77,
        "userAverageProgress": 50
    }
}
```

## get_user_total_connexion_time

Get the total connexion time on platform for a specific user.

**Request:**

| Key      | Value                                                         |
|:---------|:--------------------------------------------------------------|
| username | _Your username, i.e. `jperry`_                                |
| api_key  | _The apiKey you received from the call to authenticate._      |
| action   | `get_user_total_connexion_time`                               |
| user     | _The user username to get the last connexion date for._       |

```
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?api_key={API_KEY}&username={USERNAME}&action=get_user_total_connexion_time&user=fapple'
```

**Successful response:**

|  Key  | Value                 | 
|:-----:|:----------------------|
| error | `false`               |
| data  | _An array of results_ |

|   Key    | Value               |
|:--------:|:--------------------|
|    id    | _The user id_       |
| username | _The user username_ |
| total_connexion_time  | _The user total connexion time_ |

Example
```json
{
    "error": false,
    "data": {
        "id": "6",
        "username": "fapple",
        "last_connexion_date": "02:26:32"
    }
}
```

## get_users

Get a list of users' id, firstname, lastname and e-mail. Filtered by status (you must provide a status, or "role", if
you prefer). From v1.11.24, providing '*' as status will return all users.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>get_users</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>status (POST)</td><td>Required: role of users you want.</td></tr>
<tr><td>id_campus (POST)</td><td>Optional: Internal (int) ID of the URL if in multi-URL setup</td></tr>
<tr><td>extra_fields (POST)</td><td>Optional: Comma-separated list of profile fields (available since 1.11.20)</td></tr>
</table>

Example

``` 
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?action=get_users&username={USERNAME}&api_key={API_KEY}&status=5&extra_fields=timezone,skype'
```

Response example:
```
    "error": false,
    "data": [
        {
            "id": "43135",
            "firstname": "Martin",
            "lastname": "McFly",
            "email": "martin@example.com",
            "username": "martin",
            "active": 1,
            "timezone": "",
            "skype": ""
        }
    ]
```
Note: "username" is only available since 1.11.20.
Note: "active" is only available since a few days *after* 1.11.20 in the Git version.

## get_users_api_keys

Get all api keys for this webservice from all user in platform.
It requires to be enabled by a configuration setting in `configuration.php` file.
```php
$_configuration['webservice_enable_adminonly_api'] = true;
```

**Request:**

| Key      | Value                                                          |
|:---------|:---------------------------------------------------------------|
| username | _Your username, i.e. `jperry`_                                 |
| api_key  | _The apiKey you received from the call to authenticate._       |
| action   | `get_users_api_keys`                                           |
| page     | _(Optional) Current position in pagination. Default is 1._     |
| per_page | _(Optional) Number of items per page. Default is 30._          |
| force    | _(Optional) Force generation of apiKey when users has no one._ |
| url_id   | _(Optional) URL id to filter by. Default is `null`._           |

Example

``` 
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?api_key={API_KEY}&username={USERNAME}&action=get_users_api_keys'
```

**Successful response:**

|  Key  | Value                           | 
|:-----:|:--------------------------------|
| error | `false`                         |
| data  | _An array of paginated results_ |

|  Key   | Value                                 | 
|:------:|:--------------------------------------|
| total  | _Total number of items_               |
|  list  | _An array of items_                   |
| length | _Number of items in the current page_ |
|  next  | _(Optional) URL to the next page_     |

|   Key    | Value               |
|:--------:|:--------------------|
|    id    | _The user id_       |
| username | _The user username_ |
| api_key  | _The user api key_  |

Example
```json
{
    "error": false,
    "data": {
        "total": 68,
        "list": [
            {
                "id": "1",
                "username": "admin",
                "api_key": "dc5be67b57217631d9a0da9af6f4fab5"
            },
            {
                "id": "30",
                "username": "jcotton",
                "api_key": null
            }
        ],
        "length": 30,
        "next": "\/main\/webservices\/api\/v2.php?api_key=dc5be67b57217631d9a0da9af6f4fab5&username=admin&page=2&per_page=30"
    }
}
```

## logout

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## message_users

Get users to whom the current user is allowed to send internal messages.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>message_users</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>q (REQUEST)</td><td>A query string to filter users on</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of [id => ..., name => ...] with details about users we can contact</td></tr>
</table>

## save_user

Create a new user.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>save_user</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>firstname (POST)</td><td></td></tr>
<tr><td>lastname (POST)</td><td></td></tr>
<tr><td>auth_source (POST)</td><td>Defaults to "platform"</td></tr>
<tr><td>status (POST)</td><td>See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/api.lib.php#L28">corresponding code</a></td><tr><td>email</td><td></td></tr>
<tr><td>loginname (POST)</td><td>The desired username</td></tr>
<tr><td>password (POST)</td><td></td></tr>
<tr><td>original_user_id_name (POST)</td><td>If this user exists in the calling system, Chamilo can keep it as a field named with a given key. This is the name of the key.</td></tr>
<tr><td>original_user_id_value (POST)</td><td>This is the value of the user ID in the external system (see previous line)</td></tr>
<tr><td>extra (POST)</td><td>Optional: An array of extra fields ('field_name' => ..., 'field_value' => ...)</td></tr>
<tr><td>language (POST)</td><td>The English name of the language of the user (english, french, spanish, etc) as a string</td></tr>
<tr><td>phone (POST)</td><td>Optional: The phone number</td></tr>
<tr><td>official_code (POST)</td><td>(Available since version 1.11.30) Optional: The official code</td></tr>
<tr><td>expiration_date (POST)</td><td></td></tr>
<tr><td>send_mail (POST) (from 1.11.28)</td><td>Optional: Whether to send an e-mail to the newly created user (use "1") or not (use "0"). Default is 0 (not sending e-mail).</td></tr>
<tr><td>check_email_duplicates (POST) (from 1.11.28)</td><td>Optional: Reject creation if this e-mail is already in use in the database.</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>The user ID (in an array) if successful. 0 (in an array) otherwise</td></tr>
</table>

Code example in PHP:

```php
<?php
/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL='https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername='USERNAME';
$webservicePassword='PASSWORD';

/**
 * Make a request to get the API key for admin user.
 *
 * @throws Exception
 *
 * @return string
 */
function authenticate() {
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : ' . $response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : ' . $jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 *
 * @throws Exception
 *
 * @return int
 */
function createUser($apiKey)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'save_user',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
                // data for new user
                'firstname' => 'Test User',
                'lastname' => 'Chamilo',
                'status' => 5, // student
                'email' => 'testuser@example.com',
                'loginname' => 'restuser',
                'password' => 'restuser',
                'original_user_id_name' => 'myplatform_user_id', // field to identify the user in the external system
                'original_user_id_value' => '1234', // ID for the user in the external system
                'extra' => [
                    [
                        'field_name' => 'age',
                        'field_value' => 29,
                    ],
                ],
                'language' => 'english',
                //'phone' => '',
                //'expiration_date' => '',
                //'send_mail' => 1,
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : ' . $response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('User not created because : ' . $jsonResponse->message);
    }
    return $jsonResponse->data[0];
}

$apiKey = authenticate();

//Creating a new user restuser
$userId = createUser($apiKey);
echo 'ID of new user: '.$userId;
```

## save_user_get_apikey

Create a user and assign its api_key.

It receives same data as in `save_user` but the response include the API key created for the user.

Response:

```json
{
  "error": false,
  "data": {
    "id": 67,
    "api_key": "1df0fec7392170874b5dfaacb8d311d5"
  }
}
```

## save_user_json

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## save_user_message

Send an internal message from the current user.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>save_user_message</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>receivers (POST)</td><td>Array of internal user IDs for the users we want to send the message to</td></tr>
<tr><td>subject (POST)</td><td>(string)</td></tr>
<tr><td>text (POST)</td><td>(string)</td></tr>
<tr><td>only_local (POST)</td><td>(Available since version 1.11.30) 0/1: Whether to notify the user (by e-mail) by default the user is notified, set it to 1 for the mail notification of new message not to be sent.</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array with the 'sent' index (currently always true)</td></tr>
</table>

## set_message_read

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## subscribe_user_to_course

Subscribe a given user to a given course.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>subscribe_user_to_course</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>course_id (POST)</td><td>Internal (int) ID of the course to subscribe to</td></tr>
<tr><td>course_code (POST)</td><td>Optional: Code (string) of the course (retrieved from the course ID if not provided)</td></tr>
<tr><td>user_id (POST)</td><td>Internal (int) ID of the user to subscribe</td></tr>
<tr><td>status (POST)</td><td> Optional int value. 5 = student, 1 = teacher, Default value is 5.</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>Array containing the boolean value <i>true</i> on success, <i>false</i> on failure</td></tr>
</table>

## subscribe_user_to_course_password

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## unsubscribe_user_from_course

Unsubscribe a given user to a given course.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>subscribe_user_to_course</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>course_id (POST)</td><td>Internal (int) ID of the course to subscribe to</td></tr>
<tr><td>course_code (POST)</td><td>Optional: Code (string) of the course (retrieved from the course ID if not provided)</td></tr>
<tr><td>user_id (POST)</td><td>Internal (int) ID of the user to subscribe</td></tr>
</table>

## update_condition_accepted

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## update_user_apikey

Update the API key for a user.

Make a POST request.

|       Key       | Value                                                   |
|:---------------:|:--------------------------------------------------------|
|     action      | `update_user_apikey`                                    |
|    username     | _Your username, i.e. jperry_                            |
|     api_key     | _The apiKey you received from the call to authenticate_ |
|     user_id     | _The ID of the user whose api key will be changed_      |
| current_api_key | _The current api_key for the user $user_id_             |

Example:

```
POST http://localhost/main/webservices/api/v2.php
Content-Type: application/x-www-form-urlencoded

action=update_user_apikey&username=bbaggins&api_key=48c1ca6928e505b704fd16a3583911a8&user_id=12&current_api_key=48c1ca6928e505b704fd16a3583911a8
```

```json
{
  "error": false,
  "data": {
    "api_key": "7453f314754fadcbbabf36b7c33a207b"
  }
}
```

## update_user_from_username

Update a user based on username (loginName).

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>update_user_from_username</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>loginName (POST)</td><td>username of the user to be updated</td></tr>
<tr><td>firstname (POST)</td><td>Optional</td></tr>
<tr><td>lastname (POST)</td><td>Optional</td></tr>
<tr><td>status (POST)</td><td>Optional See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/api.lib.php#L28">corresponding code</a></td>
<tr><td>email (POST)</td><td>Optional</td></tr>
<tr><td>address (POST)</td><td>Optional</td></tr>
<tr><td>roles (POST)</td><td>Optional</td></tr>
<tr><td>profile_completed (POST)</td><td>Optional: To enable or disable</td></tr>
<tr><td>auth_source (POST)</td><td>Optional: Platform is the platform type set by default</td></tr>
<tr><td>official_code (POST)</td><td>Optional: Code with which the user is displayed</td></tr>
<tr><td>picture_uri (POST)</td><td>Optional: uri address of the profile picture</td></tr>
<tr><td>creator_id (POST)</td><td>Optional</td></tr>
<tr><td>competences (POST)</td><td>Optional</td></tr>
<tr><td>diplomas (POST)</td><td>Optional</td></tr>
<tr><td>openarea (POST)</td><td>Optional</td></tr>
<tr><td>teach (POST)</td><td>Optional</td></tr>
<tr><td>productions (POST)</td><td>Optional</td></tr>
<tr><td>active (POST)</td><td>Optional: To enable or disable the user's ability to log in (0 or 1)</td></tr>
<tr><td>openid (POST)</td><td>Optional</td></tr>
<tr><td>theme (POST)</td><td>Optional</td></tr>
<tr><td>hr_dept_id (POST)</td><td>Optional</td></tr>
<tr><td>language (POST)</td><td>Optional: The English name of the language of the user (english, french, spanish, etc) as a string</td></tr>
<tr><td>phone (POST)</td><td>Optional: The phone number</td></tr>
<tr><td>expiration_date (POST)</td><td>Optional: Set the expiration date of the account. Format  yyyy-mm-dd hh:ii:ss</td></tr>
<tr><td>extra (POST)</td><td>Optional: An array of extra fields ('field_name' => ..., 'field_value' => ...)</td></tr>
<tr><td>enabled (POST)</td><td>Deprecated: do not use</td></tr>
<tr><td>new_login_name (POST) (from 1.11.28)</td><td>Optional: new username for the user to be updated (WARNING: this requires keeping track of the update on the calling system, as username used as unique identifier in other web services)</td></tr>
</table>

Successful response:

```json
{
  "error": false,
  "data": [
    true
  ]
}
```

Bad answer with an illegal field:

```json
{
  "error": true,
  "message": "Unsupported update. 'username_canonical'"
}

```

Curl example:<br>
`
curl --location --request POST '{your_chamilo_url}/main/webservices/api/v2.php' \ `
<br>`--form 'action=update_user_from_username' `
<br>`--form 'username=jperry' \ `
<br>`--form 'api_key={api_key}' \ `
<br>`--form 'loginName=mlanoix' \ `
<br>`--form 'firstname=new firstname' \ `
<br>`--form 'lastname=new lastname' \ `
<br>`--form 'status=1' \ `
<br>`--form 'email=new_email@test.com' \ `
<br>`--form 'active=1' \ `
<br>`--form 'address=new address' \ `
<br>`--form 'profile_completed=1' \ `
<br>`--form 'official_code=new_official_code' \ `
<br>`--form 'expiration_date=2026-10-06 00:00:00' \ `
<br>`--form 'teach=teach as'
`
Code example in PHP:

```php
<?php
/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL='https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername='USERNAME';
$webservicePassword='PASSWORD';

/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,

    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 *
 * @return int
 * @throws Exception
 *
 */
function updateUserFromUsername($apiKey)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,

    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            // data for the user who makes the request
            'action' => 'update_user_from_username',
            'username' => $webserviceUsername,
            'api_key' => $apiKey,
            // data for the user to be updated
            'loginName' => 'TestUser',
            'firstname' => 'Test User',
            'lastname' => 'Chamilo',
            'status' => 5, // student
            'email' => 'testuser@example.com',
            'active' => 1,
            'extra' => [
                [
                    'field_name' => 'age', // The "age" user extra field needs to already be created on Chamilo
                    'field_value' => 35,
                ],
            ],
            'language' => 'english',
            'expiration_date' => '2025-12-31 23:59:59',
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('User not updated because : '.$jsonResponse->message);
    }
    return $jsonResponse->data[0];
}


$apiKey = authenticate();

//update user TestUser
if (updateUserFromUsername($apiKey)){
    echo 'User updated successfully';
}


```

## update_user_pause_training

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## user_courses

Get a list of courses of the user calling this service.

Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>user_courses</td>
	</tr>
	<tr>
		<td>username</td>
		<td>Your username, i.e. <i>jperry</i></td>
	</tr>
        <tr>
		<td>user_id</td>
		<td>Optional search the user id instead by username</td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>The apiKey you received from the call to <i>authenticate</i></td>
	</tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>data</td>
		<td>An array of courses. See <a href="https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L235">corresponding code</a></td>
	</tr>
</table>

```json

{
  "error": false,
  "data": [
    {
      "id": 1,
      "title": "Course Tittle",
      "code": "COURSE_CODE",
      "directory": "CourseDirectory",
      "urlPicture": "http://YOURCHAMILO/main/img/session_default.png",
      "teachers": "Teacher",
      "isSpecial": false
    }
  ]
}

```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=user_courses' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}'
```

Code example in PHP:

```php
<?php

/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL = 'https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername = 'USERNAME';
$webservicePassword = 'PASSWORD';
/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 *
 * @return int
 * @throws Exception
 *
 */
function getUserCourses($apiKey)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,
]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'user_courses',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $content = $response->getBody()->getContents();
    $jsonResponse = json_decode($content, true);

    if ($jsonResponse['error']) {
        throw new Exception('Can not make user_courses : '.$jsonResponse['message']);
    }
    return $jsonResponse['data'];
}

$apiKey = authenticate();


//Get a list of courses of the user calling this service.
$userCourses = getUserCourses($apiKey);
echo json_encode($userCourses);


```

## user_courses_by_dates

Get a list of courses of the user between two dates.
Returns a list of courses, visible tests and taken tests.

Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>user_courses_by_dates</td>
	</tr>
	<tr>
		<td>username</td>
		<td>Your username, i.e. <i>jperry</i></td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>The apiKey you received from the call to <i>authenticate</i></td>
	</tr>
    <tr>
        <td>user_id</td>
        <td>The ID of the user whose courses will be searched</td>
    </tr>
        <tr>
                <td>start_date</td>
                <td>The date from which to start looking (YYYY-MM-DD format)</td>
        </tr>
        <tr>
                <td>end_date</td>
                <td>The date until which to look (YYYY-MM-DD format)</td>
        </tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>data</td>
		<td>An array of courses. See <a href="https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L235">corresponding code</a></td>
	</tr>
</table>

```json

{
  "error": false,
  "data": [
   {
      "course_code":"BIGUPLOAD002",
      "course_title":"BIGUPLOAD 002",
      "visible_tests":[
         {
            "0":"quiz001",
            "1":0,
            "id":"83",
            "url":"http:\/\/my.chamilo118.com\/main\/exercise\/overview.php?cidReq=BIGUPLOAD002&id_session=0&gidReq=0&&exerciseId=83",
            "name":"quiz001"
         },
         {
            "0":"quiz002",
            "1":0,
            "id":"84",
            "url":"http:\/\/my.chamilo118.com\/main\/exercise\/overview.php?cidReq=BIGUPLOAD002&id_session=0&gidReq=0&&exerciseId=84",
            "name":"quiz002"
         }
      ],
      "taken_tests":[
         
      ]
   },
   {
      "course_code":"BIGUPLOAD003",
      "course_title":"BIGUPLOAD003",
      "visible_tests":[
         {
            "0":"quiz001",
            "1":0,
            "id":"79",
            "url":"http:\/\/my.chamilo118.com\/main\/exercise\/overview.php?cidReq=BIGUPLOAD003&id_session=0&gidReq=0&&exerciseId=79",
            "name":"quiz001"
         }
      ],
      "taken_tests":[
         
      ]
   }
  ]
}
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=user_courses_by_dates' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}' \
--form 'user_id=70' \
--form 'start_date=2011-01-01' \
--form 'end_date=2022-10-07'

```

## user_message_read

Mark a specific message (in the social network interface) as read.

Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>user_message_read</td>
	</tr>
	<tr>
		<td>username</td>
		<td>Your username, i.e. <i>jperry</i></td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>The apiKey you received from the call to <i>authenticate</i></td>
	</tr>
	<tr>
		<td>messages (POST)</td>
		<td>A list of IDs for the messages to update</td>
	</tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>data</td>
		<td>An array indexed on message ID with the status of the change (boolean true on success, false on failure)</td>
	</tr>
</table>

```json
{
  "error": false,
  "data": {
    "1": false,
    "2": false
  }
}
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
   --form 'action=user_message_read' \
   --form 'username={USERNAME}' \
   --form 'api_key={api_key}' \
   --form 'messages[]=1' \
   --form 'messages[]=2'

```

Code example in PHP:

```php
<?php

/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL = 'https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername = 'USERNAME';
$webservicePassword = 'PASSWORD';
/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 *
 * @return int
 * @throws Exception
 *
 */
function getUserMessageRead($apiKey)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'user_message_read',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
                'messages' => [
                    1,
                    2,
                    3
                ]
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $content = $response->getBody()->getContents();
    $jsonResponse = json_decode($content, true);

    if ($jsonResponse['error']) {
        throw new Exception('Can not get user_messages_read : '.$jsonResponse['message']);
    }
    return $jsonResponse['data'];
}

$apiKey = authenticate();


//Mark a specific message (in the social network interface) as read.
$userMessagesRead = getUserMessageRead($apiKey);
echo json_encode($userMessagesRead);

```

## user_message_unread

Mark a specific message (in the social network interface) as "unread".

Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>user_message_unread</td>
	</tr>
	<tr>
		<td>username</td>
		<td>Your username, i.e. <i>jperry</i></td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>The apiKey you received from the call to <i>authenticate</i></td>
	</tr>
	<tr>
		<td>messages (POST)</td>
		<td>A list of IDs for the messages to update</td>
	</tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>data</td>
		<td>An array indexed on message ID with the status of the change (boolean true on success, false on failure)</td>
	</tr>
</table>

```json
{
  "error": false,
  "data": {
    "1": false,
    "2": false
  }
}
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=user_message_unread' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}' \
--form 'messages[]=1' \
--form 'messages[]=2'

```

Code example in PHP:

```php
<?php

/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL = 'https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername = 'USERNAME';
$webservicePassword = 'PASSWORD';

/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 *
 * @return int
 * @throws Exception
 *
 */
function getUserMessageUnread($apiKey)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'user_message_unread',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
                'messages' => [
                    1,
                    2,
                    3
                ]
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $content = $response->getBody()->getContents();
    $jsonResponse = json_decode($content, true);

    if ($jsonResponse['error']) {
        throw new Exception('Can not get user_messages_unread : '.$jsonResponse['message']);
    }
    return $jsonResponse['data'];
}

$apiKey = authenticate();


//Mark a specific message (in the social network interface) as "unread".
$userMessagesUnread = getUserMessageUnread($apiKey);
echo json_encode($userMessagesUnread);


```

## user_messages

Get the internal messages received on the platform (as the current user)

Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>user_messages</td>
	</tr>
	<tr>
		<td>username</td>
		<td>Your username, i.e. <i>jperry</i></td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>The apiKey you received from the call to <i>authenticate</i></td>
	</tr>
	<tr>
		<td>last (POST)</td>
		<td>The ID of the last user message that was read. Defaults to 0 to start from the first message.</td>
	</tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>data</td>
		<td>An array of messages details. See <a href="https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L194">corresponding code</a></td>
	</tr>
</table>

```json
{
  "error": false,
  "data": []
}
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=user_messages' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}'
```

Code example in PHP:

```php

<?php
/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL='https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername='USERNAME';
$webservicePassword='PASSWORD';

/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
        ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 *
 * @return int
 * @throws Exception
 *
 */
function getUserMessages($apiKey)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,
        ]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'user_messages',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $content = $response->getBody()->getContents();
    $jsonResponse = json_decode($content,true);

    if ($jsonResponse['error']) {
        throw new Exception('Can not get user_messages : '.$jsonResponse['message']);
    }
    return $jsonResponse['data'];
}

$apiKey = authenticate();


//Read user mesages
$userMessages = getUserMessages($apiKey);
echo json_encode($userMessages);

```

## user_messages_received

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## user_messages_sent

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## user_profile

Get information about your user profile (not the right service to get information from another user).

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>user_profile</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of user profile information. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L702">corresponding code</a></td></tr>
</table>

```json
{
  "error": false,
  "data": {
    "pictureUri": "http://YOURCHAMILO/main/img/unknown.jpg",
    "id": 1,
    "status": 1,
    "fullName": "lastname, firstname",
    "username": "admin",
    "officialCode": "ADMIN",
    "phone": "(000) 001 02 03",
    "extra": [
      {
        "display_text": "Skype",
        "value": "",
        "variable": "skype"
      },
      {
        "display_text": "LinkedInUrl",
        "value": "",
        "variable": "linkedin_url"
      }
    ]
  }
}
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=user_profile' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}' 
```

Php Example:

```php
<?php
/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL = 'https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername = 'USERNAME';
$webservicePassword = 'PASSWORD';

/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 *
 * @return int
 * @throws Exception
 *
 */
function getUserProfile($apiKey)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'user_profile',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $content = $response->getBody()->getContents();
    $jsonResponse = json_decode($content, true);

    if ($jsonResponse['error']) {
        throw new Exception('cant get user profile because : '.$jsonResponse['message']);
    }
    return $jsonResponse['data'];
}

$apiKey = authenticate();


//Get the list of calendar events from inside the given course.
$userProfile = getUserProfile($apiKey);
echo json_encode($userProfile);

```

## username_exist

Return if a username already exist

Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>username_exist</td>
	</tr>
	<tr>
		<td>username</td>
		<td>Your username, i.e. <i>jperry</i></td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>The apiKey you received from the call to <i>authenticate</i></td>
	</tr>
	<tr>
		<td>loginname (POST)</td>
		<td>Username we want to know if it exist</td>
	</tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>data</td>
		<td>Boolean true if loginname exist</td>
	</tr>
</table>

```json
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=username_exist' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}' \
--form 'loginname={loginname}' 
```

Php Example:

```php
<?php

/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL = 'https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername = 'USERNAME';
$webservicePassword = 'PASSWORD';

/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,

    ]);


    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 *
 * @return int
 * @throws Exception
 *
 */
function getUserNameExist($apiKey, $loginname)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,

    ]);


    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'username_exist',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
                'loginname' => $loginname,
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $content = $response->getBody()->getContents();
    $jsonResponse = json_decode($content, true);

    if ($jsonResponse['error']) {
        throw new Exception('cant get user profile because : '.$jsonResponse['message']);
    }
    return $jsonResponse['data'][0];
}

$apiKey = authenticate();


//Return if a username already exist
$userNameExist = getUserNameExist($apiKey, 'admin');
if ($userNameExist == true) {
    echo "User name exist";
} else {
    echo "User doesnt name exist";

}


```

## users_profiles_by_extra_field

Get the (filtered) list of users from an extra field value.
Only returns a list of users who have that extra field set to the given value.

Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>users_profiles_by_extra_field</td>
	</tr>
	<tr>
		<td>username</td>
		<td>Your username, i.e. <i>jperry</i></td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>The apiKey you received from the call to <i>authenticate</i></td>
	</tr>
        <tr>
                <td>field_name</td>
                <td>Your extra field variable</td>
        </tr>
        <tr>
                <td>field_value</td>
                <td>Your extra field value</td>
        </tr>
        <tr>
                <td>active</td>
                <td>Optional: Filter only active users (1) or get all users (0 or ignore this parameter) (only available since 1.11.20)</td>
        </tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>data</td>
		<td>An array of users (pictureUri, id, status, fullName, username, officialCode, phone).</td>
	</tr>
</table>

```json

{
  "error": false,
  "data": [
    {
       "1":{
          "pictureUri":"http:\/\/{CHAMILO_ URL}\/main\/img\/unknown.jpg",
          "id":70,
          "status":5,
          "fullName":"test student",
          "username":"studenttest",
          "officialCode":"",
          "phone":""
       },
       "2":{
          "pictureUri":"http:\/\/{CHAMILO_ URL}\/main\/img\/unknown.jpg",
          "id":88,
          "status":5,
          "fullName":"Carlos Flores",
          "username":"student03",
          "officialCode":"",
          "phone":""
       }
    }
  ]
}
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=users_profiles_by_extra_field' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}' \
--form 'field_name=proyecto' \
--form 'field_value=001'

```

## view_message

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## view_user_profile

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## course_agenda

Get the list of calendar events from inside the given course.

Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>course_agenda</td>
	</tr>
	<tr>
		<td>username</td>
		<td>Your username, i.e. <i>jperry</i></td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>The apiKey you received from the call to <i>authenticate</i></td>
	</tr>
	<tr>
		<td>course</td>
		<td>Internal ID of the course in Chamilo</td>
	</tr>
	<tr>
		<td>session</td>
		<td>Optional: the internal ID of the session</td>
	</tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>data</td>
		<td>An array of events. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L501">corresponding code</a></td>
	</tr>
</table>

```json
{
  "error": false,
  "data": []
}
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=course_agenda' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}' \
--form 'course=1' 
```

Php Example:

```php
<?php
/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL = 'https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername = 'USERNAME';
$webservicePassword = 'PASSWORD';
/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 *
 * @return int
 * @throws Exception
 *
 */
function getCourseAgenda($apiKey, $courseId)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'course_agenda',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
                'course' => $courseId
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $content = $response->getBody()->getContents();
    $jsonResponse = json_decode($content, true);

    if ($jsonResponse['error']) {
        throw new Exception('cant get course agenda because : '.$jsonResponse['message']);
    }
    return $jsonResponse['data'];
}

$apiKey = authenticate();


//Get the list of calendar events from inside the given course.
$courseAgenda = getCourseAgenda($apiKey,1);
echo json_encode($courseAgenda);
 
```

## course_announcement

Get one specific course announcement

Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>course_announcement</td>
	</tr>
	<tr>
		<td>username</td>
		<td>Your username, i.e. <i>jperry</i></td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>The apiKey you received from the call to <i>authenticate</i></td>
	</tr>
	<tr>
		<td>course</td>
		<td>Internal ID of the course in Chamilo</td>
	</tr>
	<tr>
		<td>session</td>
		<td>Optional: the internal ID of the session</td>
	</tr>
	<tr>
		<td>announcement (POST)</td>
		<td>Internal ID of the announcement</td>
	</tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>data</td>
		<td>An array of information about the announcement. See <a href="https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L441">corresponding code</a></td>
	</tr>
</table>

```json

```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=course_announcement' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}' \
--form 'course=1' \
--form 'announcement=1'
```

Code example in PHP:

```php
<?php
/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL = 'https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername = 'USERNAME';
$webservicePassword = 'PASSWORD';
/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 *
 * @return int
 * @throws Exception
 *
 */
function getCourseAnnouncement($apiKey, $courseId, $announcementId)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'course_announcement',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
                'course' => $courseId,
                'announcement ' => $announcementId,
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $content = $response->getBody()->getContents();
    $jsonResponse = json_decode($content, true);

    if ($jsonResponse['error']) {
        throw new Exception('Can not make course_announcement : '.$jsonResponse['message']);
    }
    return $jsonResponse['data'];
}

$apiKey = authenticate();


//Get one specific course announcement
$courseAnnouncement = getCourseAnnouncement($apiKey,1,1);
echo json_encode($courseAnnouncement);

```

## course_announcements

Get the announcements published in the given course.

Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>course_announcements</td>
	</tr>
	<tr>
		<td>username</td>
		<td>Your username, i.e. <i>jperry</i></td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>The apiKey you received from the call to <i>authenticate</i></td>
	</tr>
	<tr>
		<td>course</td>
		<td>Internal ID of the course in Chamilo</td>
	</tr>
	<tr>
		<td>session</td>
		<td>Optional: the internal ID of the session from which we want the documents</td>
	</tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>data</td>
		<td>An array of announcements. See <a href="https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L408">corresponding code</a></td>
	</tr>
</table>

```json
{
  "error": false,
  "data": []
}
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=course_announcements' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}' \
--form 'course=1'
```

Code example in PHP:

```php
<?php


```

## course_descriptions

Get descriptions for a given course (from the "course description" tool). This service is not "session-aware" at this
time.

Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>course_descriptions</td>
	</tr>
	<tr>
		<td>username</td>
		<td>Your username, i.e. <i>jperry</i></td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>The apiKey you received from the call to <i>authenticate</i></td>
	</tr>
	<tr>
		<td>course</td>
		<td>Internal ID of the course in Chamilo</td>
	</tr>
	<tr>
		<td>fields</td>
		<td>Optional array of extra fields names. If the given extra fields exist for the course in which this description lies, it will return the value for the course, or an empty string if the field exist but it has no value for this course.</td>
	</tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>data</td>
		<td>An array of course descriptions. See <a href="https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L294">corresponding code</a></td>
	</tr>
</table>

Example output (with a "client" extra field on the course):
```json
{
  "error": false,
  "data": [
    {
      "id": "1",
      "title": "General description",
      "content": "<p>This is a great course, you should definitely subscribe!</p>\r\n",
      "extra_client": "ZARA"
    }
  ]
}
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=course_descriptions' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}' \
--form 'course=1'
```

Code example in PHP:

```php
<?php
/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL = 'https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername = 'USERNAME';
$webservicePassword = 'PASSWORD';
/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 *
 * @return int
 * @throws Exception
 *
 */
function getCourseDescription($apiKey, $courseId)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'course_descriptions',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
                'course' => $courseId,
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $content = $response->getBody()->getContents();
    $jsonResponse = json_decode($content, true);

    if ($jsonResponse['error']) {
        throw new Exception('Can not make course_descriptions : '.$jsonResponse['message']);
    }
    return $jsonResponse['data'];
}

$apiKey = authenticate();


//Get the list of documents in the given course.
$courseDescription = getCourseDescription($apiKey,1);
echo json_encode($courseDescription);


```

## course_documents

Get the list of documents in the given course.

Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>course_documents</td>
	</tr>
	<tr>
		<td>username</td>
		<td>Your username, i.e. <i>jperry</i></td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>The apiKey you received from the call to <i>authenticate</i></td>
	</tr>
	<tr>
		<td>course</td>
		<td>Internal ID of the course in Chamilo</td>
	</tr>
	<tr>
		<td>session</td>
		<td>Optional: the internal ID of the session from which we want the documents</td>
	</tr>
	<tr>
		<td>dir_id (POST)</td>
		<td>Optional: an ID of a specific directory to filter those documents</td>
	</tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>data</td>
		<td>An array of documents information. See <a href="https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L356">corresponding code</a></td>
	</tr>
</table>

```json
{
  "error": false,
  "data": []
}
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=course_documents' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}' \
--form 'course=1'
```

Php Example:

```php
<?php

/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL = 'https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername = 'USERNAME';
$webservicePassword = 'PASSWORD';

/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 *
 * @return int
 * @throws Exception
 *
 */
function getCourseDocuments($apiKey, $courseId)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'course_documents',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
                'course' => $courseId,
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $content = $response->getBody()->getContents();
    $jsonResponse = json_decode($content, true);

    if ($jsonResponse['error']) {
        throw new Exception('cant get course documents because : '.$jsonResponse['message']);
    }
    return $jsonResponse['data'];
}

$apiKey = authenticate();


//Get the list of documents in the given course.
$courseDescription = getCourseDocuments($apiKey,1);
echo json_encode($courseDescription);

```

## course_exercises

Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>course_exercises</td>
	</tr>
	<tr>
		<td>username</td>
		<td>Your username, i.e. <i>jperry</i></td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>The apiKey you received from the call to <i>authenticate</i></td>
	</tr>
	<tr>
		<td>course</td>
		<td>Internal ID of the course in Chamilo</td>
	</tr>
	<tr>
		<td>session</td>
		<td>Optional: the internal ID of the session</td>
	</tr>
        <tr>
		<td>fields</td>
		<td>Optional array of extra field names. If provided, the service will return the values for the given fields in an item called "extra_" and the name of the field. Note that this will first search for that extra field in the exercise, but if not found, it will also look for that extra field in the course (in which the exercise is found).</td>
        </tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>data</td>
		<td>A list of exercises (including non active ones, check the 'active' field).</td>
	</tr>
</table>

```json
{
    "error": false,
    "data": {
        "283": {
            "iid": "283",
            "c_id": "111",
            "id": "283",
            "title": "FINAL TEST",
            "description": "",
            "sound": "",
            "type": "2",
            "random": "0",
            "random_answers": "0",
            "active": "0",
            "results_disabled": "0",
            "access_condition": null,
            "max_attempt": "0",
            "start_time": null,
            "end_time": null,
            "feedback_type": "0",
            "expired_time": "0",
            "session_id": null,
            "propagate_neg": "0",
            "save_correct_answers": "0",
            "review_answers": "0",
            "random_by_category": "0",
            "text_when_finished": "",
            "display_category_name": "0",
            "pass_percentage": "70",
            "question_selection_type": "1",
            "hide_question_title": "0",
            "hide_attempts_table": "0",
            "extra_client": "ZARA",
            "created_by": "jdoe",
            "updated_by": "jdoe"
        }
    }
}
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=course_exercises' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}'   \
--form 'course={courseId}' 
```

## course_forum

Get details about a specific forum.

Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>course_forum</td>
	</tr>
	<tr>
		<td>username</td>
		<td>Your username, i.e. <i>jperry</i></td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>The apiKey you received from the call to <i>authenticate</i></td>
	</tr>
	<tr>
		<td>course</td>
		<td>Internal ID of the course in Chamilo</td>
	</tr>
	<tr>
		<td>session</td>
		<td>Optional: the internal ID of the session</td>
	</tr>
	<tr>
		<td>forum (POST)</td>
		<td>The ID of a specific forum in the course</td>
	</tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>data</td>
		<td>A mixed array with information about the forum and its threads. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L633">corresponding code</a> and following lines</td>
	</tr>
</table>

```json
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=course_forum' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}'   \
--form 'course={courseId}'   \
--form 'forum={forumId}'     
```

Php Example:

```php
<?php
/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL = 'https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername = 'USERNAME';
$webservicePassword = 'PASSWORD';

/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 * @param $courseId
 * @param $forumId
 *
 * @return array
 * @throws Exception
 */
function getCourseForum($apiKey, $courseId, $forumId)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'course_forum',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
                'course' => $courseId,
                'forum' => $forumId,
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $content = $response->getBody()->getContents();
    $jsonResponse = json_decode($content, true);

    if ($jsonResponse['error']) {
        throw new Exception('cant get course documents because : '.$jsonResponse['message']);
    }
    return $jsonResponse['data'];
}

$apiKey = authenticate();


//Get details about a specific forum.
$courseForum = getCourseForum($apiKey,1,1);
echo json_encode($courseForum);

```

## course_forumcategories

Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>course_forumcategories</td>
	</tr>
	<tr>
		<td>username</td>
		<td>Your username, i.e. <i>jperry</i></td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>The apiKey you received from the call to <i>authenticate</i></td>
	</tr>
	<tr>
		<td>course</td>
		<td>Internal ID of the course in Chamilo</td>
	</tr>
	<tr>
		<td>session</td>
		<td>Optional: the internal ID of the session</td>
	</tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>data</td>
		<td>A list of forum categories. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L601">corresponding code</a></td>
	</tr>
</table>

```json
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=course_forumcategories' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}'   \
--form 'course={courseId}' 
```

Php Example:

```php
<?php

/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL = 'https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername = 'USERNAME';
$webservicePassword = 'PASSWORD';

/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 * @param $courseId
 *
 * @return array
 * @throws Exception
 */
function getCourseForumCategories($apiKey, $courseId)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'course_forumcategories',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
                'course' => $courseId,
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $content = $response->getBody()->getContents();
    $jsonResponse = json_decode($content, true);

    if ($jsonResponse['error']) {
        throw new Exception('cant get course documents because : '.$jsonResponse['message']);
    }
    return $jsonResponse['data'];
}

$apiKey = authenticate();


//A list of forum categories
$courseForumCategories = getCourseForumCategories($apiKey,1);
echo json_encode($courseForumCategories);

```

## course_forumthread

Get details about a specific forum thread.

Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>course_forumthread</td>
	</tr>
	<tr>
		<td>username</td>
		<td>Your username, i.e. <i>jperry</i></td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>The apiKey you received from the call to <i>authenticate</i></td>
	</tr>
	<tr>
		<td>course</td>
		<td>Internal ID of the course in Chamilo</td>
	</tr>
	<tr>
		<td>session</td>
		<td>Optional: the internal ID of the session</td>
	</tr>
	<tr>
		<td>forum (POST)</td>
		<td>The internal ID of the forum</td>
	</tr>
	<tr>
		<td>thread (POST)</td>
		<td>The internal ID of the thread</td>
	</tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>data</td>
		<td>A mixed array with information about the thread and a list of posts inside that thread. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L670">corresponding code</a> and following lines</td>
	</tr>
</table>

/**

* @param $apiKey
*
* @return int
* @throws Exception
*

*/

```json
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=course_forumthread' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}' \
--form 'course={courseId}' \
--form 'forum={forumId}' \
--form 'forum={forumId}' \
--form 'thread={threadId}'
```

Php Example:

```php
<?php
/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL = 'https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername = 'USERNAME';
$webservicePassword = 'PASSWORD';

/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 * @param $courseId
 * @param $threadId
 *
 * @return array
 * @throws Exception
 */
function getCourseForumThread($apiKey, $courseId,$forumId,$threadId)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'course_forumthread',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
                'course' => $courseId,
                'forum' => $forumId,
                'thread' => $threadId,
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $content = $response->getBody()->getContents();
    $jsonResponse = json_decode($content, true);

    if ($jsonResponse['error']) {
        throw new Exception('cant get course documents because : '.$jsonResponse['message']);
    }
    return $jsonResponse['data'];
}

$apiKey = authenticate();


//Get details about a specific forum thread.
$courseForumThread = getCourseForumThread($apiKey,1,1,1);
echo json_encode($courseForumThread);

```

## course_gradebook

Get results from the Assesments (Gradebook) tool for all students in a given course.
Columns and rows from the list view of the results table.

Call:
<table>
    <tr>
        <th>Key</th>
        <th>Value</th>
    </tr>
    <tr>
        <td>username</td>
        <td>Your username, i.e. <code>jperry</code></td>
    </tr>
    <tr>
        <td>api_key</td>
        <td>The apiKey you received from the call to <i>authenticate</i></td>
    </tr>
    <tr>
        <td>action</td>
        <td><code>course_gradebook</code></td>
    </tr>
	<tr>
		<td>course</td>
		<td>Internal ID of the course in Chamilo</td>
	</tr>
	<tr>
		<td>session</td>
		<td>Optional: the internal ID of the session</td>
	</tr>
</table>

cURL example:
```bash
curl -G 'http://{YOUR_CHAMILO}/main/webservices/api/v2.php' \
  --data-urlencode 'api_key={USER_API_KEY}' \
  --data-urlencode 'username={USERNAME}' \
  --data-urlencode 'action=course_gradebook' \
  --data-urlencode 'course=1' \
  --data-urlencode 'session=1'
```
```json
{
    "error": false,
    "data": {
        "headers": [
            {
                "key": "col_0",
                "label": "Pr\u00e9nom",
                "group_label": null
            },
            {
                "key": "col_1",
                "label": "Nom",
                "group_label": null
            },
            {
                "key": "col_2",
                "label": "Nom d'utilisateur",
                "group_label": null
            },
            {
                "key": "col_3",
                "label": "Skype",
                "group_label": null
            },
            {
                "key": "col_4",
                "label": "Eval 02\n20 %",
                "group_label": "Categor\u00eda 01\n40 %"
            },
            {
                "key": "col_5",
                "label": "Eval 03\n20 %",
                "group_label": "Categor\u00eda 01\n40 %"
            },
            {
                "key": "col_6",
                "label": "sous-total",
                "group_label": "Categor\u00eda 01\n40 %"
            },
            {
                "key": "col_7",
                "label": "Eval 01 10 %",
                "group_label": null
            },
            {
                "key": "col_8",
                "label": "TOTAL",
                "group_label": null
            }
        ],
        "rows": [
            {
                "col_0": "Angelica",
                "col_1": "Baggins",
                "col_2": "abaggins",
                "col_3": null,
                "col_4": "70 %\n(14 \/ 20)",
                "col_5": "85 %\n(17 \/ 20)",
                "col_6": "78 %\n(31 \/ 40)",
                "col_7": "60 %\n(12 \/ 20)",
                "col_8": "74 %\n(37 \/ 50)"
            },
            {
                "col_0": "Bilbo",
                "col_1": "Baggins",
                "col_2": "bbaggins",
                "col_3": null,
                "col_4": "80 %\n(16 \/ 20)",
                "col_5": "85 %\n(17 \/ 20)",
                "col_6": "83 %\n(33 \/ 40)",
                "col_7": "100 %\n(20 \/ 20)",
                "col_8": "86 %\n(43 \/ 50)"
            },
            {
                "col_0": "Bodo",
                "col_1": "Proudfoot",
                "col_2": "bproudfoot",
                "col_3": null,
                "col_4": "0 %\n(0 \/ 20)",
                "col_5": "0 %\n(0 \/ 20)",
                "col_6": "0 %\n(0 \/ 40)",
                "col_7": "0 %\n(0 \/ 20)",
                "col_8": "0 %\n(0 \/ 50)"
            }
        ]
    }
}
```

## course_learnpath

Get redirected to a specific learning path (through a _Location_ header).

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>course_learnpath</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>course</td><td>Internal ID of the course in Chamilo</td></tr>
<tr><td>session</td><td>Optional: the internal ID of the session</td></tr>
<tr><td>lp_id (REQUEST)</td><td>Internal ID of the learning path. If not defined, defaults to "1" (which doesn't really make sense for now)</td></tr>
</table>

Response:
This service redirects the caller to the learning path (web).

## course_learnpaths

Get a list of learning paths inside a specific course.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>course_learnpaths</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>course</td><td>Internal ID of the course in Chamilo</td></tr>
<tr><td>session</td><td>Optional: the internal ID of the session</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>A list of learning paths categories from the course, containing lists of learning paths. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L811">corresponding code</a></td></tr>
</table>

## course_links

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## course_lp_progress

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## course_notebooks

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>course_notebooks</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>course</td><td>Internal ID of the course in Chamilo</td></tr>
<tr><td>session</td><td>Optional: the internal ID of the session</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of notebooks. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L529">corresponding code</a></td></tr>
</table>

## course_works

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## delete_work_corrections

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## delete_work_student_item

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## download_forum_attachment

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## download_work

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## download_work_comment_attachment

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## download_work_folder

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## get_course_quiz_mdl_compat

This service roughly matches what the call to MDL's API core_course_get_contents function returns.

Call:

Method: POST

| Key | Value |
|-----|-------|
|action|get_course_quiz_mdl_compat|
|username|Your username, i.e. jperry|
|api_key|The apiKey you received from the call to authenticate|
|course|The course ID|
|session|Optional. The session ID|

Response:

Array of modules like MDL. Example:

```json
[
  {
    "id": 2,
    "name": "Tests",
    "visible": 1,
    "summary": "",
    "summaryformat": 1,
    "section": 1,
    "hiddenbynumsections": 0,
    "uservisible": true,
    "modules": [
      {
        "id": 2,
        "url": "http://localhost/mdl/mod/quiz/view.php?id=2",
        "name": "Quiz One",
        "instance": 1,
        "visible": 1,
        "uservisible": true,
        "visibleoncoursepage": 1,
        "modicon": "http://localhost/mde/theme/image.php/boost/quiz/1589385181/icon",
        "modname": "quiz",
        "modplural": "Tests",
        "availability": null,
        "indent": 0,
        "onclick": "",
        "afterlink": null,
        "customdata": "",
        "noviewlink": false,
        "completion": 1,
        "completiondata": {
          "state": 0,
          "timecompleted": 0,
          "overrideby": null,
          "valueused": false
        }
      }
    ]
  }
]
```

## get_test_average_results_list

Get tests result data.

Not suport for sessions.

By default, we give a pass grade if the score is greater than 50%.

Call:

Method: POST

| Key | Value |
|-----|-------|
|action|get_test_average_results_list|
|ids| (array) A comma-separated list of numerical c_quiz.iid|
|fields| (array) Optional. A comma-separated list of extra fields that should be returned for each quiz. Extra fields will be returned as a list of fields prefixed by "extra_".|
|api_key|The apiKey you received from the call to authenticate|

Response:

List of test results data:


```json

{
  "error": false,
  "data": [
    {
      "id": 4,
      "title": "aiken",
      "created_by": "jdoe",
      "updated_by": "jdoe",
      "type": "ExerciseAtTheEndOfTheTest",
      "completion": 0,
      "completion_method": "Success on users count",
      "number_of_last_attempts": 1,
      "average_score_in_percent": 0,
      "extra_client": "",
      "extra_country": ""
    }
  ]
}

```

## get_test_updates_list

Get all tests with last user attempt and his datetime

Call:

Method: POST

| Key | Value |
|-----|-------|
|action|get_test_updates_list|
|api_key|The apiKey you received from the call to authenticate|
|fields|Optional array of extra field names. If provided, the service will return the values for the given fields in an item called "extra_" and the name of the field. Note that this will first search for that extra field in the exercise, but if not found, it will also look for that extra field in the course (in which the exercise is found).|

Response:

Note that extra fields are returned with an `extra_` prefix, and that `created_by` and `updated_by` provide the username of the user who created or modified the test.

List of tests:


```json

{
  "error": false,
  "data": [
    {
      "id": "4",
      "title": "aiken",
      "last_attempt_time": "2022-10-07 08:12:15",
      "last_attempt_username": "admin",
      "c_id": "11",
      "extra_client": "ZARA",
      "created_by": "jdoe",
      "updated_by": "jdoe"
    }
  ]
}

```

## get_work_list

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## get_work_student_list

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## get_work_students_without_publications

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## get_work_users

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## put_course_work_visibility

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## save_course_notebook

Add a notebook entry in the given course/session

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>save_course_notebook</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>course</td><td>Internal ID of the course in Chamilo</td></tr>
<tr><td>session</td><td>Optional: the internal ID of the session</td></tr>
<tr><td>title (POST)</td><td>The title of the personal notebook entry</td></tr>
<tr><td>text (POST)</td><td>Contents of the personal notebook entry</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array containing the index 'registered' with the ID (iid) of the added notebook</td></tr>
</table>

## save_forum_post

Add a forum post to a given forum (sessions not supported at this time).

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>save_forum_post</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>title (POST)</td><td>The title for the new forum post</td></tr>
<tr><td>text (POST)</td><td>The post text itself</td></tr>
<tr><td>thread (POST)</td><td>(int)</td></tr>
<tr><td>forum (POST)</td><td>(int)</td></tr>
<tr><td>parent (POST)</td><td>(int)</td></tr>
<tr><td>notify (POST)</td><td>(int)</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array containing the index 'registered' with the ID (iid) of the added post</td></tr>
</table>

## save_forum_thread

Add a forum thread in the given forum.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>save_forum_thread</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>course</td><td>Internal ID of the course in Chamilo</td></tr>
<tr><td>session</td><td>Optional: the internal ID of the session</td></tr>
<tr><td>title (POST)</td><td>The title of the thread</td></tr>
<tr><td>text (POST)</td><td>The text of the thread</td></tr>
<tr><td>forum (POST)</td><td>Internal (int) ID of the forum</td></tr>
<tr><td>notify (POST)</td><td>0/1: Whether to notify the user (by e-mail) of any subsequent change to the thread</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array containing the index 'registered' with the ID (iid) of the added thread</td></tr>
</table>

## set_thread_notify

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## view_course_home

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## view_document_in_frame

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## view_quiz_tool

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## view_survey_tool

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## course_details_by_code

Get course information that matches your search term. This request works for platform administrators and teachers.

Call:
<table>
    <tr>
        <th>Key</th>
        <th>Value</th>
    </tr>
    <tr>
        <td>username</td>
        <td>Your username, i.e. <code>jperry</code></td>
    </tr>
    <tr>
        <td>api_key</td>
        <td>The apiKey you received from the call to <i>authenticate</i></td>
    </tr>
    <tr>
        <td>action</td>
        <td>`course_details_by_code`</td>
    </tr>
    <tr>
        <td>q</td>
        <td>Search tern. 3 chars as minimum</td>
    </tr>
    <tr>
        <td>session_id</td>
        <td>Optional: the internal ID of the session from which we want the info</td>
    </tr>
</table>

cURL example:
```bash
curl -G 'http://{YOUR_CHAMILO}/main/webservices/api/v2.php' \
  --data-urlencode 'api_key={USER_API_KEY}' \
  --data-urlencode 'username={USERNAME}' \
  --data-urlencode 'action=course_details_by_code' \
  --data-urlencode 'q=eng'
```
```json
{
  "error": false,
  "data": [
    {
      "id": 2,
      "title": "English for beginners",
      "code": "INGLES",
      "directory": "INGLES",
      "urlPicture": null,
      "teachers": "Jean Dupont"
    }
  ]
}
```

## course_info

Get information about one course in particular

Call:
<table>
    <tr>
        <th>Key</th>
        <th>Value</th>
    </tr>
    <tr>
        <td>action</td>
        <td>course_info</td>
    </tr>
    <tr>
        <td>username</td>
        <td>Your username, i.e. <i>jperry</i></td>
    </tr>
    <tr>
        <td>api_key</td>
        <td>The apiKey you received from the call to <i>authenticate</i></td>
    </tr>
    <tr>
        <td>course</td>
        <td>The internal course ID of a course in Chamilo (which you can get through user_courses, for example)</td>
    </tr>
    <tr>
        <td>session</td>
        <td>Optional: the internal ID of the session from which we want the info (the available tools, mainly)</td>
    </tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>data</td>
		<td>An array of courses information. See <a href="https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L263">corresponding code</a></td>
	</tr>
</table>

```json
{
  "error": false,
  "data": {
    "id": 1,
    "title": "English for beginners",
    "code": "ENGLISH101",
    "directory": "ENGLISH101",
    "urlPicture": null,
    "teachers": "TEACHER",
    "tools": [
      {
        "type": "course_description"
      },
      {
        "type": "calendar_event"
      },
      {
        "type": "document"
      },
      {
        "type": "learnpath"
      },
      {
        "type": "link"
      },
      {
        "type": "quiz"
      },
      {
        "type": "announcement"
      },
      {
        "type": "forum"
      },
      {
        "type": "dropbox"
      },
      {
        "type": "user"
      },
      {
        "type": "group"
      },
      {
        "type": "chat"
      },
      {
        "type": "student_publication"
      },
      {
        "type": "survey"
      },
      {
        "type": "wiki"
      },
      {
        "type": "gradebook"
      },
      {
        "type": "glossary"
      },
      {
        "type": "notebook"
      }
    ]
  }
}
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=course_info' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}' \
--form 'course=1'
```

Code example in PHP:

```php
<?php

/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL = 'https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername = 'USERNAME';
$webservicePassword = 'PASSWORD';

/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 *
 * @return int
 * @throws Exception
 *
 */
function getCourseInfo($apiKey, $courseId)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'course_info',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
                'course' => $courseId,
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $content = $response->getBody()->getContents();
    $jsonResponse = json_decode($content, true);

    if ($jsonResponse['error']) {
        throw new Exception('Can not make course_info : '.$jsonResponse['message']);
    }
    return $jsonResponse['data'];
}

$apiKey = authenticate();


//Get information about one course in particular
$courseInfo = getCourseInfo($apiKey,1);
echo json_encode($courseInfo);

```

## courses_details_by_extra_field

Get the list of courses from extra field included count of visible exercises.
Returns a list of courses.

Call:
<table>
    <tr>
        <th>Key</th>
        <th>Value</th>
    </tr>
    <tr>
        <td>action</td>
        <td>courses_details_by_extra_field</td>
    </tr>
    <tr>
        <td>username</td>
        <td>Your username, i.e. <i>jperry</i></td>
    </tr>
    <tr>
        <td>api_key</td>
        <td>The apiKey you received from the call to <i>authenticate</i></td>
    </tr>
    <tr>
        <td>field_name</td>
        <td>Your extra field variable</td>
    </tr>
    <tr>
        <td>field_value</td>
        <td>Your extra field value</td>
    </tr>
</table>

Response:
<table>
    <tr>
        <th>Key</th>
        <th>Value</th>
    </tr>
    <tr>
        <td>data</td>
        <td>An array of courses include the count of visible exercises. See <a href="https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L235">corresponding code</a></td>
    </tr>
</table>

```json
{
  "error": false,
  "data": [
    {
      "24":{
        "id":"AVANCEDELECCIONNOGUARDADA",
        "real_id":"24",
        "code":"AVANCEDELECCIONNOGUARDADA",
        "name":"CURSO 02 - PROYECTO 001",
        "title":"CURSO 02 - PROYECTO 001",
        "official_code":"AVANCEDELECCIONNOGUARDADA",
        "visual_code":"AVANCEDELECCIONNOGUARDADA",
        "sysCode":"AVANCEDELECCIONNOGUARDADA",
        "path":"AVANCEDELECCIONNOGUARDADA",
        "directory":"AVANCEDELECCIONNOGUARDADA",
        "creation_date":"2021-10-18 19:17:48",
        "titular":null,
        "tutor_name":null,
        "language":"english",
        "extLink":{
           "url":"http:\/\/",
           "name":""
        },
        "categoryCode":null,
        "category_code":null,
        "categoryName":null,
        "visibility":"2",
        "subscribe_allowed":"1",
        "subscribe":"1",
        "unsubscribe":"0",
        "course_language":"english",
        "activate_legal":false,
        "legal":null,
        "show_score":"1",
        "department_name":"",
        "department_url":"http:\/\/",
        "registration_code":null,
        "disk_quota":"100034150",
        "course_public_url":"http:\/\/{YOUR_CHAMILO}\/courses\/AVANCEDELECCIONNOGUARDADA\/index.php",
        "course_sys_path":"\/var\/www\/{YOUR_CHAMILO}\/app\/courses\/AVANCEDELECCIONNOGUARDADA\/",
        "add_teachers_to_sessions_courses":"0",
        "course_image_source":"",
        "course_image":"http:\/\/{YOUR_CHAMILO}\/main\/img\/icons\/48\/course.png",
        "course_image_large_source":"",
        "course_image_large":"http:\/\/{YOUR_CHAMILO}\/main\/img\/session_default.png",
        "count_visible_tests":0
      },
      "70":{
        "id":"BIGUPLOAD002",
        "real_id":"70",
        "code":"BIGUPLOAD002",
        "name":"BIGUPLOAD 002",
        "title":"BIGUPLOAD 002",
        "official_code":"BIGUPLOAD002",
        "visual_code":"BIGUPLOAD002",
        "sysCode":"BIGUPLOAD002",
        "path":"BIGUPLOAD002",
        "directory":"BIGUPLOAD002",
        "creation_date":"2022-04-05 17:26:10",
        "titular":null,
        "tutor_name":null,
        "language":"english",
        "extLink":{
           "url":"http:\/\/",
           "name":""
        },
        "categoryCode":null,
        "category_code":null,
        "categoryName":null,
        "visibility":"2",
        "subscribe_allowed":"1",
        "subscribe":"1",
        "unsubscribe":"0",
        "course_language":"english",
        "activate_legal":false,
        "legal":null,
        "show_score":"1",
        "department_name":"",
        "department_url":"http:\/\/",
        "registration_code":null,
        "disk_quota":"100034150",
        "course_public_url":"http:\/\/{YOUR_CHAMILO}\/courses\/BIGUPLOAD002\/index.php",
        "course_sys_path":"\/var\/www\/{YOUR_CHAMILO}\/app\/courses\/BIGUPLOAD002\/",
        "add_teachers_to_sessions_courses":"0",
        "course_image_source":"",
        "course_image":"http:\/\/{YOUR_CHAMILO}\/main\/img\/icons\/48\/course.png",
        "course_image_large_source":"",
        "course_image_large":"http:\/\/{YOUR_CHAMILO}\/main\/img\/session_default.png",
        "count_visible_tests":2
      }
    }
  ]
}
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=courses_details_by_extra_field' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}' \
--form 'user_id=71' \
--form 'field_name=proyecto' \
--form 'field_value=001'

```

## delete_course

Delete a course. Very dangerous service to use!

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>delete_course</td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>course_id</td><td>Course id</td></tr>
<tr><td>course_code</td><td>Or course code (optional)</td></tr>
</table>

## get_courses

Get a list of all the courses of the given URL (if multi-URL setup).

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>get_courses</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>id_campus (POST)</td><td>Internal (int) ID of the URL (use "1" if you don't know)</td></tr>
</table>

Response example:
```
{
    "error": false,
    "data": [
        {
            "id": "13",
            "room_id": null,
            "title": "Business Intelligence 3",
            "code": "BI3",
            "directory": "BI3",
            "course_language": "english",
            "description": "Course Description",
            "category_code": "PC",
            "visibility": "2",
            "show_score": "1",
            "tutor_name": null,
            "visual_code": "BI3",
            "department_name": null,
            "department_url": "",
            "disk_quota": "100000000",
            "last_visit": "2022-12-27 22:48:54",
            "last_edit": "2022-12-27 14:21:27",
            "creation_date": "2022-12-27 14:21:27",
            "expiration_date": "2023-12-27 14:21:27",
            "subscribe": "1",
            "unsubscribe": "0",
            "registration_code": null,
            "legal": null,
            "activate_legal": null,
            "add_teachers_to_sessions_courses": null,
            "course_type_id": null,
            "real_id": "13"
        }
    ]
}
```

## get_courses_from_extra_field

Get a list of all the courses of the given URL (if multi-URL setup) that matches an extra field value.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>get_courses</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>extra_field_variable</td><td>Your extra field variable</td></tr>
<tr><td>extra_field_value</td><td>Your extra field value</td></tr>
<tr><td>id_campus (POST)</td><td>Internal (int) ID of the URL (use "1" if you don't know)</td></tr>
</table>

## get_users_subscribed_to_course

Get subscribed users

Call:

Method: POST

| Key | Value |
|-----|-------|
|action|get_users_subscribed_to_course|
|course| (int) Course id |
|api_key|The apiKey you received from the call to authenticate|

Response:

List of users:

Where status_rel: 1 = teacher 5 = student

```json

{
  "error": false,
  "data": [
    {
      "user_id": "16",
      "username": "acalabaza",
      "firstname": "Aldo",
      "lastname": "Calabaza",
      "status_rel": "5"
    }
  ]
}

```

## save_course

Create a new empty course.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>save_course</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>id_campus (POST)</td><td>The ID of the URL if multi-URL campus. It will be added in the wanted_code. 
For example, 
`$params['wanted_code'] = 'CAMPUS_'.$idCampus.'_'.$wantedCode;`
Defaults to 1 (which is the right one if not using multi-URL)</td></tr>
<tr><td>title (POST)</td><td>(string) The title of the course</td></tr>
<tr><td>wanted_code (POST)</td><td>(string) The code expected for the course (unique, so if a conflict occurs, Chamilo will try to generate a variation of that code)</td></tr>
<tr><td>remove_campus_id_from_wanted_code (POST)</td><td>(int) Removes the 'CAMPUS_'.$idCampus.'_' from the wanted code. </td></tr>
<tr><td>disk_quota (POST)</td><td>The maximum size of the course documents, expressed in *bytes*!!! (not MB)</td></tr>
<tr><td>language (POST)</td><td>(string) Course language, i.e. english, french, spanish</td></tr>
<tr><td>visibility (POST)</td><td>A visibility status (from 0 to 4). See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/api.lib.php#L61">corresponding code</a></td></tr>
<tr><td>extra_ABC</td><td>Where ABC is the name of an extra field variable. </td></tr>
<tr><td>course_template</td><td>The ID of the course to use as template. Only when the <code>teacher_can_select_course_template</code> setting is enabled</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of results and course info. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L1180">corresponding code</a></td></tr>
</table>

CURL example

Request:
```bash
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
  --form 'api_key=ADMIN_USER_API_KEY' \
  --form 'username=admin' \
  --form 'action=save_course' \
  --form 'title=Course with template' \
  --form 'language=spanish' \
  --form 'wanted_code=SPANISH2026I' \
  --form 'visibility=2' \
  --form 'course_template=3'
```
Response:
```json
{
    "error": false,
    "data": {
        "status": true,
        "id": "23",
        "code_course": "CAMPUS1SPANISH2026I",
        "title_course": "Course with template",
        "extra_fields": [],
        "message": "Course CAMPUS1SPANISH2026I added."
    }
}
```

## update_course

Update an existing course. Requires administrator permissions.

Call:

| Key             | Value                                                                                                                                                     |
|:----------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------|
| action          | `update_course`                                                                                                                                           |
| username        | Your username, i.e. `jperry`                                                                                                                              |
| api_key         | The apiKey you received from the call to `authenticate`                                                                                                   |
| course_id       | (int) Internal ID of the course. Required if `course_code` is not provided.                                                                               |
| course_code     | (string) Course code. Required if `course_id` is not provided.                                                                                            |
| title           | (optional, string) New title of the course.                                                                                                               |
| language        | (optional, string) Course language, e.g. `english`, `french`, `spanish`.                                                                                  |
| visibility      | (optional, int) Visibility status from 0 to 4. See [corresponding code](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/api.lib.php#L61). |
| disk_quota      | (optional, int) Maximum size for course documents, in _bytes_.                                                                                            |
| category_code   | (optional, string) Course category code.                                                                                                                  |
| department_name | (optional, string) Department name.                                                                                                                       |
| department_url  | (optional, string) Department URL.                                                                                                                        |
| subscribe       | (optional, int) Whether self-subscription is allowed: `1` = yes, `0` = no.                                                                                |
| unsubscribe     | (optional, int) Whether self-unsubscription is allowed: `1` = yes, `0` = no.                                                                              |
| extra_ABC       | (optional) Where `ABC` is the name of an extra field variable.                                                                                            |

Response:

| Key          | Value                              |
|:-------------|:-----------------------------------|
| message      | Translated confirmation message.   |
| id           | Internal ID of the updated course. |
| course_code  | Course code of the updated course. |
| course_title | Title of the updated course.       |

cURL example:

```bash
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
  --form 'action=update_course' \
  --form 'username={USERNAME}' \
  --form 'api_key={api_key}' \
  --form 'course_code={COURSE CODE}' \
  --form 'title=Edited by API' \
  --form 'category_code=PCSKILL21' \
  --form 'extra_foo=bar'
```

```
{
    "error": false,
    "data": {
        "message": "Mise \u00e0 jour enregistr\u00e9e",
        "id": "14",
        "code_course": "000976MX",
        "title_course": "Edited by API"
    }
}
```

## view_my_courses

It allows the user to view his courses list in "My Courses" page .

**Request**

Method: GET

| Key      | Value                                                    |
|:---------|:---------------------------------------------------------|
| username | _Your username, i.e. `jperry`_                           |
| api_key  | _The apiKey you received from the call to authenticate._ |
| action   | `view_my_courses`                                        |

**Response**

302 Redirect.

## add_courses_session

Add some courses to the given session. Warning: courses not given in the list and already present in the session will
be *removed* from the session (with possibly dramatic consequences).

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>add_courses_session</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>id_session (POST)</td><td>The internal (int) ID of the session to add the courses to</td></tr>
<tr><td>list_courses (POST)</td><td>An array of internal course IDs that we want to add to the session.</td></tr>
<tr><td>import_assignments (POST)</td><td>Import the course base assignments into the session or not. (int value 1 or 0)</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of results. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L1180">corresponding code</a></td></tr>
</table>

```json
{
  "error": false,
  "data": {
    "status": true,
    "message": "Update successful"
  }
}
```

Curl example:<br>
`curl --location --request POST '{your_chamilo_url}/main/webservices/api/v2.php' \ ` <br>
` --form 'action=add_courses_session' \ ` <br>
` --form 'username=jperry' \ ` <br>
` --form 'api_key={api_key}' \ ` <br>
` --form 'id_session=1' \ ` <br>
` --form 'list_courses[]=1' \ ` <br>
` --form 'list_courses[]=2' \ ` <br>
` --form 'list_courses[]=3' \ ` <br>
` --form 'import_assignments=1'`

Code example in PHP:

```php
<?php
/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of addCoursesToSession() below to suit your needs.
 */

use GuzzleHttp\Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL='https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername='USERNAME';
$webservicePassword='PASSWORD';

/**
 * Make a request to get the API key for admin user.
 *
 * @throws Exception
 *
 * @return string
 */
function authenticate() {
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : ' . $response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : ' . $jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 *
 * @throws Exception
 *
 * @return int
 */
function addCoursesToSession($apiKey)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'add_courses_session',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
                // data for courses and session
                'id_session' => 1,
                'import_assignments' => 1,
                'list_courses' => [
                    [
                        '1',
                        '2',
                        '3',
                    ],
                ],
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : ' . $response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Courses not added because : ' . $jsonResponse->message);
    }
    return $jsonResponse->data[0];
}

$apiKey = authenticate();

//adding courses with id 1, 2, 3 to session with id 1
if (addCoursesToSession($apiKey){
    {echo 'Courses successfully added';}
}
```

## add_session_course_coaches

Add coaches to a course in a session.

Call:

| Key        | Value                                                   |
|------------|---------------------------------------------------------|
| api_key    | The apiKey you received from the call to `authenticate` |
| username   | Your username, i.e. `jperry`                            |
| action     | `add_session_course_coaches`                            |
| id_session | The internal (int) ID of the session                    |
| course_id  | The internal (int) ID of the course                     |
| coach_id   | Array of user IDs to be added as course coaches         |

cURL example:
```bash
curl --location --request POST 'http://{YOUR_CHAMILO}/main/webservices/api/v2.php' \
  --form 'api_key={USER_API_KEY}' \
  --form 'username={USERNAME}' \
  --form 'action=add_session_course_coaches' \
  --form 'id_session=1' \
  --form 'course_id=1' \
  --form 'coach_id[]=9' \
  --form 'coach_id[]=7'
```
Response:
```json
{
    "error": false,
    "data": []
}
```

## create_session_from_model

Creating a new session based on a model and updating indicated fields

Call:
Http method: POST

Key | Value
:----:|-------
action | create_session_from_model
username | Your username, i.e. _jperry_
api_key | The apiKey you received from the call to _authenticate_
modelSessionId | Internal (int) ID of the session to use as a model
sessionName | Name of the new session
startDate | Starting date of the new session
endDate | Ending date of the new session
extraFields | (optional) An array of extra fields to be set for the new session like extrafields[extraFieldName]=extraFieldValue
duplicateAgendaContent | (optional) A boolean, it allows duplicate the agenda events from the model session course in the new session with its relative dates

```curl
curl --location --request POST 'http://localhost/main/webservices/api/v2.php' \
--form 'action=create_session_from_model' \
--form 'username=admin' \
--form 'api_key=dc5be67b57217631d9a0da9af6f4fab5' \
--form 'model_session_id=3' \
--form 'sessionName=A new session' \
--form 'startDate=2021-12-22 22:00:00' \
--form 'endDate=2022-01-22 22:00:00'
```

Response:

```json
{
  "error": false,
  "data": [
    1
  ]
}
```

`data`: Array with new session id

## get_session_from_extra_field

Get the internal session ID of the corresponding session.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>get_session_from_extra_field</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>field_name (POST)</td><td>Name of the extra field to search the session on</td></tr>
<tr><td>field_value (POST)</td><td>value that will be searched for</td></tr>
</table>

```curl
curl --location --request POST 'http://localhost/main/webservices/api/v2.php' \
--form 'action=get_session_from_extra_field' \
--form 'username=admin' \
--form 'api_key=dc5be67b57217631d9a0da9af6f4fab5' \
--form 'field_name=external_session_id' \
--form 'field_value=23' \
```

Response:
```
{
    "error": false,
    "data": [
        4
    ]
}
```

## get_session_info

Get the internal session details of the corresponding session.
Available from v1.11.38.

|   Key    | Value                                                   |
|:--------:|---------------------------------------------------------|
|  action  | `session_info`                                          |
| username | Your username, i.e. _jperry_                            |
| api_key  | The apiKey you received from the call to _authenticate_ |
| session  | The internal (int) ID of the session                    |

cURL example:

```bash
curl --location --request POST 'http://{YOUR_CHAMILO}/main/webservices/api/v2.php' \
  --form 'username=admin' \
  --form 'api_key=bb23085b472ce06afe212f1e09c4605e' \
  --form 'action=session_info' \
  --form 'session=1'
```
```json
{
    "error": false,
    "data": {
        "id": 1,
        "name": "session 01",
        "access_start_date": "2025-04-24 21:55:00",
        "access_end_date": null,
        "extra_fields": [
            {
                "value": "bar baz",
                "variable": "foobar",
                "display_text": "Foo Bar"
            }
        ]
    }
}
```

## get_session_info_from_extra_field

Get the internal session details of the corresponding session.
Available from v1.11.30.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>get_session_info_from_extra_field</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>field_name (POST)</td><td>Name of the extra field to search the session on</td></tr>
<tr><td>field_value (POST)</td><td>value that will be searched for</td></tr>
</table>

cURL example:
```bash
curl --location --request POST 'http://{YOUR_CHAMILO}/main/webservices/api/v2.php' \
  --form 'username={USERNAME}' \
  --form 'api_key={USER_API_KEY}' \
  --form 'action=get_session_info_from_extra_field' \
  --form 'field_name=external_session_id' \
  --form 'field_value=23'
```
```json
{
    "error": false,
    "data": [
        {
            "id": 4,
            "name": "All English",
            "access_start_date": "2022-12-27 13:43:00",
            "access_end_date": "2023-04-29 22:00:00",
            "extra_fields": [
                {
                    "value": "23",
                    "variable": "external_session_id",
                    "display_text": "External session id"
                }
            ]
        }
    ]
}
```

## get_sessions

Get a list of sessions. Optionally filtered by URL ID

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>get_sessions</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>id_campus (POST)</td><td>Optional: The internal (int) ID of the URL, if using multi-URL mode</td></tr>
</table>

Example request (Postman):


![get_sessions](https://github.com/chamilo/chamilo-lms/assets/609839/518face4-1e04-4759-a8c2-b5cbb44bd970)


Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of results</td></tr>
</table>

```json
{
  "error": false,
  "data": [
    {
      "id": "1",
      "name": "First session",
      "access_start_date": "2022-09-01 14:00:00",
      "access_end_date": "2023-01-31 22:45:00"
    }
  ]
}
```

Curl example:<br>
`curl --location --request POST '{your_chamilo_url}/main/webservices/api/v2.php' \ ` <br>
` --form 'action=get_sessions' \ ` <br>
` --form 'username=jperry' \ ` <br>
` --form 'api_key={api_key}' \ ` <br>
` --form 'id_campus=1' \ `

## get_course_sessions

Get the list of sessions to which a given course belongs.

Call:

| Key           | Value                                                   |
|---------------|---------------------------------------------------------|
| action        | get_course_sessions                                     |
| username      | Your username, i.e. *jperry*                            |
| api_key       | The apiKey you received from the call to *authenticate* |
| course (POST) | The internal (int) ID of the course                     |

Response:

| Key  | Value                                                                                                                                                                                 |
|------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| data | An array of sessions where each item includes its *id*, *name*, *access_start_date*, *access_end_date* and an *extra_fields* array (each with *value*, *variable* and *display_text*) |

Curl example:
```bash
curl --location --request POST '{your_chamilo_url}/main/webservices/api/v2.php' \ 
  --form 'action=get_course_sessions' \ 
  --form 'username=jperry' \ 
  --form 'api_key={api_key}' \ 
  --form 'course=10'
```
```json
{
  "error": false,
  "data": [
    {
      "id": 1,
      "name": "ses 01",
      "access_start_date": "2025-04-24 21:55:00",
      "access_end_date": null,
      "extra_fields": [
        {
          "value": "bar baz",
          "variable": "foobar",
          "display_text": "Foo Bar"
        }
      ]
    }
  ]
}
```

## get_users_subscribed_to_session

Get the list of users subscribed to the given session.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>get_users_subscribed_to_session</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>id_session (POST)</td><td>The internal (int) ID of the session</td></tr>
<tr><td>move_info (POST)</td><td>Optional: 0 or 1, whether we want information about users having moved between sessions at some point (a special, little used, extra feature of Chamilo)</td></tr>
</table>

Example request (Postman):

![get_users_subscribed_to_session](https://github.com/chamilo/chamilo-lms/assets/609839/2af99c65-eeaf-4d9b-a190-c17615d9a115)

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of user cards where:<br>- status is mostly 0<br>- moved_to is a session ID where the user has moved<br>-moved_status is a number representing the state of the move<br>- moved_at is a datetime of the move</td></tr>
</table>

```json
{
  "error": false,
  "data": [
    {
      "user_id": "1",
      "username": "mmcfly",
      "firstname": "Marty",
      "lastname": "McFly",
      "status": "0",
      "moved_to": null,
      "moved_status": null,
      "moved_at": null
    }
  ]
}
```

Curl example:<br>
`curl --location --request POST '{your_chamilo_url}/main/webservices/api/v2.php' \ ` <br>
` --form 'action=get_users_subscribed_to_session' \ ` <br>
` --form 'username=jperry' \ ` <br>
` --form 'api_key={api_key}' \ ` <br>
` --form 'id_session=1' \ ` <br>
` --form 'move_info=1'`

## save_session

Create a new session.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>save_session</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>name (POST)</td><td>The name of the session</td></tr>
<tr><td>coach_username (POST)</td><td>Internal user_id (int) of the user to be considered a general coach for the session</td></tr>
<tr><td>access_start_date (POST)</td><td>Date of start of access (used for all dates). Format: yyyy-mm-dd hh:ii:ss</td></tr>
<tr><td>access_end_date (POST)</td><td>Date of end of access (used for all dates). Format: yyyy-mm-dd hh:ii:ss</td></tr>
<tr><td>description (POST)</td><td>The session description (rarely used except in sessions catalogue)</td></tr>
<tr><td>id_campus (POST)</td><td>Optional: internal (int) ID of the URL, if in a multi-URL setup and we do not create the session in the default URL</td></tr>
<tr><td>extra (POST)</td><td>A table of session extra fields like extra[extra_EXTRAFIELDNAME] = value</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>Array of results. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L1180">corresponding code</a></td></tr>
</table>

```json

{
  "error": false,
  "data": {
    "status": true,
    "message": "A new session has been created",
    "id_session": 2
  }
}
```

Curl example:<br>
`curl --location --request POST '{your_chamilo_url}/main/webservices/api/v2.php' \ ` <br>
` --form 'action=save_session' \ ` <br>
` --form 'api_key={api_key}' \ ` <br>
` --form 'username={username}' \ ` <br>
` --form 'name=Session api test' \ ` <br>
` --form 'coach_username=3' \ ` <br>
` --form 'access_start_date=2020-09-10 00:00:00' \ ` <br>
` --form 'access_end_date=2026-09-10 00:00:00' \ ` <br>
` --form 'description=Session api description'`

Code example in PHP:

```php
<?php

/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL='https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername='USERNAME';
$webservicePassword='PASSWORD';

/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
        'verify' => false,
    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 *
 * @return int
 * @throws Exception
 *
 */
function createSession($apiKey)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,
        'verify' => false,
    ]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'save_session',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
                // data for new session
                'name' => 'Test Session',
                'coach_username' => 1, // user_id of CoachUsername that needs to already exist in Chamilo
                'access_start_date' => '2020-01-15 15:00:00',
                'access_end_date' => '2021-01-15 15:00:00',
                'description' => 'My complete text description of the session',
                'extra' => [
                    [
                        'extra_Price' => '200', // the "Price" session extra field needs to be already created in Chamilo
                    ],
                ],
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $content = $response->getBody()->getContents();
    $jsonResponse = json_decode($content,true);

    if ($jsonResponse['error']) {
        throw new Exception('Session not created because : '.$jsonResponse['message']);
    }
    return $jsonResponse['data']['id_session'];
}

$apiKey = authenticate();


//Creating a new session Test Session
$sessionId = createSession($apiKey);
echo 'ID of new session: '.$sessionId;
```

## delete_session

Delete a session and all data associated with it. Requires administrator permissions.

| Key             | Value                                                     |
|:----------------|:----------------------------------------------------------|
| action          | `delete_session`                                          |
| username        | _Your username, i.e. `jperry`_                            |
| api_key         | _The apiKey you received from the call to `authenticate`_ |
| session_id      | (int, required) Internal ID of the session to delete.     |

Response:

| Key     | Value                                                                            |
|:--------|:---------------------------------------------------------------------------------|
| status  | `true` on success, `false` on failure.                                           |
| message | Translated confirmation message including the session name, or an error message. |

cURL example:

```bash
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
  --form 'action=delete_session' \
  --form 'username={username}' \
  --form 'api_key={api_key}' \
  --form 'session_id=3'
```

```json
{
    "error": false,
    "data": {
        "status": true,
        "message": "Supprim\u00e9s: lang"
    }
}
```

## subscribe_course_to_session_from_extra_field

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## subscribe_user_to_session_from_extra_field

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## subscribe_user_to_session_from_username

Subscribe user based on username (loginName) to the given session.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>subscribe_user_to_session_from_username</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>sessionId (POST)</td><td>Internal (int) ID of the session to subscribe the user to</td></tr>
<tr><td>loginName (POST)</td><td>username of the user to be added to the session</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>Array with boolean indicating the success or not</td></tr>
</table>

## subscribe_users_to_session

Subscribe a list of users to the given session.

`subscribe_users_to_session` name only available since 1.11.20, was previously `add_users_session` (still supported)

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>add_users_session</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>id_session (POST)</td><td>Internal (int) ID of the session to add users to</td></tr>
<tr><td>list_users (POST)</td><td>An array of users (int) IDs</td></tr>
</table>

Example request (Postman):

![subscribe_users_to_session](https://github.com/chamilo/chamilo-lms/assets/609839/98c075e0-2aee-4438-8492-83ab7beaf14d)

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>Array with status (currently only returns true)</td></tr>
</table>

```json
{
  "error": false,
  "data": {
    "status": true,
    "message": "Users added"
  }
}

```

Curl request example:<br>
`curl --location --request POST '{your_chamilo_url}/main/webservices/api/v2.php' \ ` <br>
` --form 'action=add_users_session' \ ` <br>
` --form 'username=jperry' \ ` <br>
` --form 'api_key={api_key}' \ ` <br>
` --form 'id_session=1' \ ` <br>
` --form 'list_users[]=2' \ ` <br>
` --form 'list_users[]=3' \ ` <br>
` --form 'list_users[]=4'`

PHP code request example:

```php
<?php
/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL='https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername='USERNAME';
$webservicePassword='PASSWORD';

/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,

    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 *
 * @return int
 * @throws Exception
 *
 */
function addUsersToSession($apiKey)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,

    ]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'add_users_session',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
                // data for users and session
                'id_session' => 1,
                'list_users' => [
                    '5',
                    '6',
                    '7',
                ],
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Users not assigned to session because : '.$jsonResponse->message);
    }
    return $jsonResponse->data[0];
}

$apiKey = authenticate();

//adding users with id 5, 6, 7 to session with id 1
if (addUsersToSession($apiKey)) {
    echo 'Users successfully added';
}


```

## unsubscribe_users_from_session

Unsubscribe users from the given session.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>get_users_subscribed_to_session</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>id_session (POST)</td><td>The internal (int) ID of the session</td></tr>
<tr><td>list_users (POST)</td><td>Array of user IDs to be removed from the session</td></tr>
</table>

Example request (Postman):

![unsubscribe_users_from_session](https://github.com/chamilo/chamilo-lms/assets/609839/ca5d6f20-6a68-46a0-b6d3-1efbfe2e43f9)


Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array containing a status and a message</td></tr>
</table>

```json
{
  "error": false,
  "data": {
      "status": true,
      "message": "User is now unsubscribed"
    }
}
```

Curl request example:<br>
`curl --location --request POST '{your_chamilo_url}/main/webservices/api/v2.php' \ ` <br>
` --form 'action=unsubscribe_users_from_session' \ ` <br>
` --form 'username=jperry' \ ` <br>
` --form 'api_key={api_key}' \ ` <br>
` --form 'id_session=1' \ ` <br>
` --form 'list_users[]=2' \ ` <br>
` --form 'list_users[]=3' \ ` <br>
` --form 'list_users[]=4'`

## update_session

update a session.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>save_session</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>session_id (POST)</td><td>(int) Internal session id to be updated</td></tr>
<tr><td>reset (POST)</td><td>Optional: boolean 0 by default to only modify the field passed in parameter. If reset is set to 1 then all the session field will be reinitialised and only the parameter passed to the call will be set.</td></tr>
<tr><td>name (POST)</td><td>(Opcional) The name of the session</td></tr>
<tr><td>id_coach (POST)</td><td>(Opcional) Internal user_id (int) of the user to be considered a general coach for the session</td></tr>
<tr><td>session_category_id (POST)</td><td>(Opcional) Internal session category id (int) of the category in which the session should be.</td></tr>
<tr><td>description (POST)</td><td>(Opcional) HTML block of the session description (text)</td></tr>
<tr><td>show_description (POST)</td><td>(Opcional) boolean to indicate if the session description should be presented</td></tr>
<tr><td>duration (POST)</td><td>(Opcional) Number of days of the session (int) only used if the session is by duration and not by dates</td></tr>
<tr><td>visibility (POST)</td><td>(Opcional) number of the time of visibility when ending the session (int) that could have the following values (1 : read only, 2 : Accessible, 3 : Not Accessible)</td></tr>
<tr><td>promotion_id (POST)</td><td>(Opcional) Internal promotion_id (int) in which the session is included</td></tr>
<tr><td>display_start_date (POST)</td><td>(Opcional) Date to show for the begining of the session. Format: yyyy-mm-dd hh:ii:ss</td></tr>
<tr><td>display_end_date (POST)</td><td>(Opcional) Date to show for the end of the session. Format: yyyy-mm-dd hh:ii:ss</td></tr>
<tr><td>access_start_date (POST)</td><td>(Opcional) Date of start of access. Format: yyyy-mm-dd hh:ii:ss</td></tr>
<tr><td>access_end_date (POST)</td><td>(Opcional) Date of end of access. Format: yyyy-mm-dd hh:ii:ss</td></tr>
<tr><td>coach_access_start_date (POST)</td><td>(Opcional) Date of start of access for coaches. Format: yyyy-mm-dd hh:ii:ss</td></tr>
<tr><td>coach_access_end_date (POST)</td><td>(Opcional) Date of end of access for coaches. Format: yyyy-mm-dd hh:ii:ss</td></tr>
<tr><td>send_subscription_notification (POST)</td><td>(Opcional) boolean to define if new users of the session will be notified of their subscription</td></tr>
<tr><td>extra (POST)</td><td>A table of session extra fields like extra[extra_EXTRAFIELDNAME] = value</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>Array of results. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L1180">corresponding code</a></td></tr>
</table>

```json

{
  "error": false,
  "data": {
    "status": true,
    "message": "Session updated",
    "id_session": "2"
  }
}
```

Curl example:<br>
`curl --location --request POST '{your_chamilo_url}/main/webservices/api/v2.php' \ ` <br>
` --form 'action=update_session' \ ` <br>
` --form 'api_key={api_key}' \ ` <br>
` --form 'username={username}' \ ` <br>
` --form 'session_id=2' \ ` <br>
` --form 'reset=0' \ ` <br>
` --form 'name=updated session name' \ ` <br>
` --form 'id_coach=3' \ ` <br>
` --form 'access_start_date=2020-09-10 00:00:00' \ ` <br>
` --form 'access_end_date=2026-09-10 00:00:00' \ ` <br>
` --form 'description=Session api description updated'`

Code example in PHP:

```php
<?php

/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL='https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername='USERNAME';
$webservicePassword='PASSWORD';

/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
        'verify' => false,
    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 *
 * @return int
 * @throws Exception
 *
 */
function updateSession($apiKey)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,
        'verify' => false,
    ]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'update_session',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
                // data for session update
                'session_id' => '2',
                'reset' => '0',
                'name' => 'updated session name',
                'id_coach' => 3, // user_id of Coach that needs to already exist in Chamilo
                'access_start_date' => '2020-01-15 15:00:00',
                'access_end_date' => '2021-01-15 15:00:00',
                'description' => 'My complete updated text description of the session',
                'extra' => [
                    [
                        'extra_Price' => '200', // the "Price" session extra field needs to be already created in Chamilo
                    ],
                ],
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $content = $response->getBody()->getContents();
    $jsonResponse = json_decode($content,true);

    if ($jsonResponse['error']) {
        throw new Exception('Session not updated because : '.$jsonResponse['message']);
    }
    return $jsonResponse['data']['id_session'];
}

$apiKey = authenticate();


//update a session with id = 2 
$sessionId = updateSession($apiKey);
echo 'ID of updated session: '.$sessionId;
```

## update_session_from_extra_field

_(Documentation pending — see [v2.php](https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/webservices/api/v2.php) for implementation details.)_

## user_sessions

Get the list of sessions of the current user

Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>user_sessions</td>
	</tr>
	<tr>
		<td>username</td>
		<td>Your username, i.e. <i>jperry</i></td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>The apiKey you received from the call to <i>authenticate</i></td>
	</tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>data</td>
		<td>An array of session categories, sessions and courses inside those sessions. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L1180">corresponding code</a></td>
	</tr>
</table>

```json
{
  "error": false,
  "data": [
    {
      "id": null,
      "name": null,
      "sessions": [
        {
          "name": "Sesion 1",
          "id": 1,
          "date": "De 30 de Septiembre del 2020 a las 12h10",
          "duration": null,
          "courses": [
            {
              "id": "1",
              "title": "English for beginners",
              "code": "ENGLISH101",
              "directory": "ENGLISH101",
              "pictureUrl": "http://YOURCHAMILO/main/img/session_default.png",
              "urlPicture": "http://YOURCHAMILO/main/img/session_default.png",
              "teachers": ""
            },
            {
              "id": "2",
              "title": "Español para iniciantes",
              "code": "SPANISH101",
              "directory": "SPANISH10116b4",
              "pictureUrl": "http://YOURCHAMILO/main/img/session_default.png",
              "urlPicture": "http://YOURCHAMILO/main/img/session_default.png",
              "teachers": ""
            },
            {
              "id": "3",
              "title": "Français pour débutants",
              "code": "FRENCH101",
              "directory": "FRENCH1018584",
              "pictureUrl": "http://YOURCHAMILO/main/img/session_default.png",
              "urlPicture": "http://YOURCHAMILO/main/img/session_default.png",
              "teachers": ""
            }
          ]
        }
      ]
    }
  ]
}
```

Curl Example:

```
curl --location --request POST 'http://YOURCHAMILO/main/webservices/api/v2.php' \
--form 'action=user_sessions' \
--form 'username={USERNAME}' \
--form 'api_key={api_key}' 
```

Php Example:

```php
<?php
/**
 * Test example to user API v2.php
 *
 * Using Guzzle' HTTP client to call the API endpoint and make requests.
 * Change URL on the first lines of createUser() below to suit your needs.
 */

use GuzzleHttp\Client as Client;

// set your URL, username and password here to use it for all webservices in this test file.
$webserviceURL = 'https://YOURCHAMILO/main/webservices/api/';
$webserviceUsername = 'USERNAME';
$webservicePassword = 'PASSWORD';

/**
 * Make a request to get the API key for admin user.
 *
 * @return string
 * @throws Exception
 *
 */
function authenticate()
{
    global $webserviceURL;
    global $webserviceUsername;
    global $webservicePassword;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post('v2.php', [
        'form_params' => [
            'action' => 'authenticate',
            'username' => $webserviceUsername,
            'password' => $webservicePassword,
        ],
    ]);

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $jsonResponse = json_decode($response->getBody()->getContents());

    if ($jsonResponse->error) {
        throw new Exception('Authentication failed because : '.$jsonResponse->message);
    }

    return $jsonResponse->data->apiKey;
}

/**
 * @param $apiKey
 *
 * @return int
 * @throws Exception
 *
 */
function getUserSessions($apiKey)
{
    global $webserviceURL;
    global $webserviceUsername;
    $client = new Client([
        'base_uri' => $webserviceURL,
    ]);

    $response = $client->post(
        'v2.php',
        [
            'form_params' => [
                // data for the user who makes the request
                'action' => 'user_sessions',
                'username' => $webserviceUsername,
                'api_key' => $apiKey,
            ],
        ]
    );

    if ($response->getStatusCode() !== 200) {
        throw new Exception('Entry denied with code : '.$response->getStatusCode());
    }

    $content = $response->getBody()->getContents();
    $jsonResponse = json_decode($content, true);

    if ($jsonResponse['error']) {
        throw new Exception('cant get user profile because : '.$jsonResponse['message']);
    }
    return $jsonResponse['data'];
}

$apiKey = authenticate();


//Get the list of sessions of the current user
$userSessions = getUserSessions($apiKey);
echo json_encode($userSessions);

```

## add_group

Creates a new group based on a name, description, type (0 for class, 1 for social group) and visibilty (1 for open to subscriptions, 2 for closed).

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>get_groups</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>name (POST)</td><td>Required: the name of the group you want to create.</td></tr>
<tr><td>description (POST)</td><td>the description of the group.</td></tr>
<tr><td>type (POST)</td><td>The group type (0 for class, 1 for social)</td></tr>
<tr><td>visibility (POST)</td><td>The group visibility (1 for open subscriptions, 2 for closed)</td></tr>
</table>

cURL example:
``` 
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?action=add_group&username={USERNAME}&api_key={API_KEY}&name=Superclass&type=0'
```

Response example (encapsulated boolean in "data"):
```
    "error": false,
    "data": [
        4
    ]
```

## add_group_sub_course

Subscribe a course to the given group.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>add_group_sub_course</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>group_id (POST)</td><td>Required: the id of the group.</td></tr>
<tr><td>course_id (POST)</td><td>Required: the id of the user.</td></tr>
</table>

cURL example:
``` 
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?action=add_group_sub_course&username={USERNAME}&api_key={API_KEY}&group_id=4&course_id=23'
```

Response example (encapsulated boolean in "data"):
```
    "error": false,
    "data": [
        [
            23
        ]
    ]
```

## add_group_sub_session

Subscribe a session to the given group.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>add_group_sub_session</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>group_id (POST)</td><td>Required: the id of the group.</td></tr>
<tr><td>session_id (POST)</td><td>Required: the id of the user.</td></tr>
</table>

cURL example:
``` 
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?action=add_group_sub_session&username={USERNAME}&api_key={API_KEY}&group_id=4&session_id=23&relation_type=2'
```

Response example (encapsulated boolean in "data"):
```
    "error": false,
    "data": [
        [
            4
        ]
    ]
```

## add_group_sub_user

Subscribe a user to the given group.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>add_group_sub_user</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>group_id (POST)</td><td>Required: the id of the group.</td></tr>
<tr><td>user_id (POST)</td><td>Required: the id of the user.</td></tr>
<tr><td>relation_type (POST)</td><td>Required: the type of relationship (1: group admin, 2: simple "reader" (student)).</td></tr>
</table>

cURL example:
``` 
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?action=add_group_sub_user&username={USERNAME}&api_key={API_KEY}&group_id=4&user_id=23&relation_type=2'
```

Response example (encapsulated boolean in "data"):
```
    "error": false,
    "data": [
        true
    ]
```

## delete_group

Delete the group of the given ID. If options are not specifically set against this in Chamilo's configuration.php file, this will also unsubscribe users of the group from all courses and sessions the group was subscribed to.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>delete_group</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>id (POST)</td><td>Required: the id of the group you want to delete.</td></tr>
</table>

cURL example:
``` 
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?action=delete_group&username={USERNAME}&api_key={API_KEY}&id=4'
```

Response example (encapsulated boolean in "data"):
```
    "error": false,
    "data": [
        4
    ]
```

## delete_group_sub_course

Unsubscribe a course from the given group.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>delete_group_sub_course</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>group_id (POST)</td><td>Required: the id of the group.</td></tr>
<tr><td>course_id (POST)</td><td>Required: the id of the course.</td></tr>
</table>

cURL example:
``` 
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?action=delete_group_sub_course&username={USERNAME}&api_key={API_KEY}&group_id=4&course_id=23'
```

Response example (encapsulated boolean in "data"):
```
    "error": false,
    "data": [
        [
            23
        ]
    ]
```

## delete_group_sub_session

Unsubscribe a session from the given group.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>delete_group_sub_session</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>group_id (POST)</td><td>Required: the id of the group.</td></tr>
<tr><td>session_id (POST)</td><td>Required: the id of the session.</td></tr>
</table>

cURL example:
``` 
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?action=delete_group_sub_session&username={USERNAME}&api_key={API_KEY}&group_id=4&session_id=23'
```

Response example (encapsulated boolean in "data"):
```
    "error": false,
    "data": [
        [
            23
        ]
    ]
```

## delete_group_sub_user

Unsubscribe a user from the given group.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>delete_group_sub_user</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>group_id (POST)</td><td>Required: the id of the group.</td></tr>
<tr><td>user_id (POST)</td><td>Required: the id of the user.</td></tr>
</table>

cURL example:
``` 
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?action=delete_group_sub_user&username={USERNAME}&api_key={API_KEY}&group_id=4&user_id=23'
```

Response example (encapsulated boolean in "data"):
```
    "error": false,
    "data": [
        {}
    ]
```

## get_group_sub_courses

Get a list of courses to which the given group is subscribed.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>get_group_sub_courses</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>id (POST)</td><td>Required: the id of the group you want to get the list from.</td></tr>
</table>

cURL example:
``` 
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?action=get_group_sub_courses&username={USERNAME}&api_key={API_KEY}&id=4'
```

Response example (encapsulated boolean in "data"):
```
    "error": false,
    "data": {
        "13": {
            "id": "13",
            "room_id": null,
            "title": "Business Intelligence 3",
            "code": "BI3",
            "directory": "BI3",
            "course_language": "english",
            "description": "Course Description",
            "category_code": "PC",
            "visibility": "2",
            "show_score": "1",
            "tutor_name": null,
            "visual_code": "BI3",
            "department_name": "",
            "department_url": "",
            "disk_quota": "100000000",
            "last_visit": "2023-07-20 14:15:33",
            "last_edit": "2022-12-27 14:21:27",
            "creation_date": "2022-12-27 14:21:27",
            "expiration_date": "2023-12-27 14:21:27",
            "subscribe": "1",
            "unsubscribe": "0",
            "registration_code": "",
            "legal": "",
            "activate_legal": "0",
            "add_teachers_to_sessions_courses": null,
            "course_type_id": null
        }
    }
```

## get_group_sub_sessions

Get a list of sessions to which the given group is subscribed.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>get_group_sub_sessions</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>id (POST)</td><td>Required: the id of the group you want to get the list from.</td></tr>
</table>

cURL example:
``` 
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?action=get_group_sub_sessions&username={USERNAME}&api_key={API_KEY}&id=4'
```

Response example (encapsulated boolean in "data"):
```
    "error": false,
    "data": {
        "1": {
            "session_id": "1",
            "name": "ASY 2022-2023",
            "description": "",
            "nbr_users": "2",
            "nbr_courses": "1"
        },
        "6": {
            "session_id": "6",
            "name": "Webinaire février 2023",
            "description": "",
            "nbr_users": "1",
            "nbr_courses": "2"
        }
    }
```

## get_group_sub_users

Get a list of users subscribed to the given group.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>get_group_sub_users</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>id (POST)</td><td>Required: the id of the group you want to get the list from.</td></tr>
</table>

cURL example:
``` 
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?action=get_group_sub_users&username={USERNAME}&api_key={API_KEY}&id=4'
```

Response example (encapsulated boolean in "data"):
```
    "error": false,
    "data": {
        "20": {
            "id": "20",
            "firstname": "Angelica",
            "lastname": "Baggins",
            "relation_type": "0"
        },
        "12": {
            "id": "12",
            "firstname": "Bilbo",
            "lastname": "Baggins",
            "relation_type": "0"
        }
    }
```

## get_groups

Get a list of groups' id, name, description, type and visibility/openness. Filtered by type (you must provide a type: 'class' is 0 and 'social' is 1). From v1.11.26, providing '*' as status will return all users.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>get_groups</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>type (POST)</td><td>Required: type of group you want.</td></tr>
</table>

cURL example:

``` 
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?action=get_groups&username={USERNAME}&api_key={API_KEY}&type=0'
```

Response example:
```
    "error": false,
    "data": [
        {
            "id": "2",
            "name": "Class 1",
            "description": "",
            "visibility": "2",
            "type": "0",
            "type_name": "class",
            "visibility_name": "closed"
        }
    ]
```
`type_name` and `visibility_name` are just literals provided to better understand `type` and `visibility` values.

## get_user_sub_group

Get a list of group ids to which the given user is subscribed to

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>get_user_sub_group</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>user_id (POST)</td><td>Required: user ID.</td></tr>
</table>

Example

``` 
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?action=get_user_sub_group&username={USERNAME}&api_key={API_KEY}&user_id=5
```

Response example:
```
    "error": false,
    "data": {
        "groups": [
            "1",
            "2",
            "5"
        ]
    }
```

## group_exists

Check if a group with the given name already exists.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>group_exists</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>name (POST)</td><td>Required: the name of the group you want to check.</td></tr>
</table>

cURL example:
``` 
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?action=group_exists&username={USERNAME}&api_key={API_KEY}&name=My%20class'
```

Response example (encapsulated boolean in "data"):
```
    "error": false,
    "data": [
        false
    ]
```

## add_campus

Add an additional URL to a multi-URL setup.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>add_campus</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>url (POST)</td><td>The desired URL for the new... URL</td></tr>
<tr><td>description (POST)</td><td>A description to be shown in the administration panel for multi-URL management</td></tr>
<tr><td>active (POST)</td><td>0 to create the new URL as "dormant", 1 to create it and make it active straight away</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>Array containing a success status and an 'id_campus' field with the ID of the new URL. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L1180">corresponding code</a></td></tr>
</table>

## delete_campus

Delete an existing URL in a multi-URL setup. Very dangerous service to use!

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>delete_campus</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>id (POST)</td><td>The internal ID of the URL</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array with 'status' and 'message' entries. Status = boolean true on success, false on failure.</td></tr>
</table>

## edit_campus

Edit the information for one existing URL in a multi-URL setup.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>edit_campus</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>id (POST)</td><td>The internal (int) ID of the URL</td></tr>
<tr><td>url (POST)</td><td>The new URL</td></tr>
<tr><td>description (POST)</td><td>A description to be shown in the administration panel for multi-URL management</td></tr>
<tr><td>active (POST)</td><td>0 to make the URL "dormant", 1 to make it active</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>Array containing the boolean value <i>true</i> on success, <i>false</i> on failure</td></tr>
</table>

## gcm_id

Google Cloud Messaging was the name of the Google service allowing for notifications to be sent to the user's mobile
app. Send your GCM registration ID to save it in Chamilo. This is only useful for mobile devices and should be ignored
otherwise.

Call:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>action</td>
		<td>gcm_id</td>
	</tr>
	<tr>
		<td>username</td>
		<td>Your username, i.e. <i>jperry</i></td>
	</tr>
	<tr>
		<td>api_key</td>
		<td>The apiKey you received from the call to <i>authenticate</i></td>
	</tr>
	<tr>
		<td>registration_id</td>
		<td></td>
	</tr>
</table>

Response:
<table>
	<tr>
		<th>Key</th>
		<th>Value</th>
	</tr>
	<tr>
		<td>status</td>
		<td>true</td>
	</tr>
</table>

## get_audit_items

Get data from the track_e_default table (which enables some WS debugging through specific event types, like access_ws_[the name of the service]).

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td>get_audit_items</tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>event_type (POST)</td><td>Required: the type of event we want. A list is available at the beginning of api.lib.php (https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/api.lib.php) around line 180 as "LOG_"-prefixed constants.</td></tr>
<tr><td>c_id (POST)</td><td>Required: the id of the group.</td></tr>
<tr><td>session_id (POST)</td><td>Required: the id of the session.</td></tr>
<tr><td>user_id (POST)</td><td>Optional: the user id of the session.</td></tr>
<tr><td>after_date (POST)</td><td>Optional: start of time period to scan (e.g. "2023-06-06" or "2023-06-06 10:03:33").</td></tr>
<tr><td>before_date (POST)</td><td>Optional: end of time period to scan (e.g. "2023-06-07" or "2023-06-07 10:03:33").</td></tr>
<tr><td>offset (POST)</td><td>Optional. Defaults to 0.</td></tr>
<tr><td>limit (POST)</td><td>Optional. Defaults to 100.</td></tr>
</table>

cURL example:
``` 
curl --location 'https://{CHAMILO_ URL}/main/webservices/api/v2.php?action=get_audit_items&username={USERNAME}&api_key={API_KEY}&event_type=access_ws_get_courses'
```

Response example (encapsulated boolean in "data"):
```
{
    "error": false,
    "data": [
        {
            "user_id": "1",
            "c_id": "0",
            "date": "2023-06-06 10:03:33",
            "event_type": "access_ws_get_courses",
            "value_type": "id_campus",
            "value": "1",
            "session_id": "0"
        },
        {
            "user_id": "1",
            "c_id": "0",
            "date": "2023-02-17 11:05:09",
            "event_type": "access_ws_get_courses",
            "value_type": "id_campus",
            "value": "1",
            "session_id": "0"
        }
    ]
}
```
# Document versions

| Date | API Version | Chamilo version after which it was modified | Commit |
|------|-------------|-----------------|--------|
| 20260414 | v2.11 | v1.11.x | Added update_course endpoint; reordered and completed documentation for 36 previously undocumented endpoints |
| 20250306 | v2.10 | v1.11.30 | Added official_code parameter to the save_user [0dd652811e00108115811e5f4e540470db3ffe62](https://github.com/chamilo/chamilo-lms/commit/0dd652811e00108115811e5f4e540470db3ffe62)  |
| 20250305 | v2.9 | v1.11.30 | Added get_user_progress_and_time_in_session [1ec72a419f48a8e5c27d2095c83ea0ffee2e043c](https://github.com/chamilo/chamilo-lms/commit/1ec72a419f48a8e5c27d2095c83ea0ffee2e043c)  |
| 20250206 | v2.8 | v1.11.30 | Added only_local option to save_user_message [0786df76a53455b0712a4605df11b1de27e6379e](https://github.com/chamilo/chamilo-lms/commit/0786df76a53455b0712a4605df11b1de27e6379e)  |
| 20250209 | v2.7 | v1.11.30 | Added get_user_info_from_username [c8ff566ff0e6c385e5fe70a789b26ea6e5e94a14](https://github.com/chamilo/chamilo-lms/commit/c8ff566ff0e6c385e5fe70a789b26ea6e5e94a14)  |
| 20250204 | v2.6 | v1.11.30 | [be0cceabfa43509b90b86c83607aa36799638c49](https://github.com/chamilo/chamilo-lms/commit/be0cceabfa43509b90b86c83607aa36799638c49) [bc2e5fde6e46a224c92a9d244dd64c15aff138d6](https://github.com/chamilo/chamilo-lms/commit/bc2e5fde6e46a224c92a9d244dd64c15aff138d6) [f4f6e1ee9383538308fcd82c5eb51562f2e6abab](https://github.com/chamilo/chamilo-lms/commit/f4f6e1ee9383538308fcd82c5eb51562f2e6abab) |
| 20231221 | v2.5 | v1.11.26 | [402025eeedfd0004ce919cc602e9f0ee158e67b8](https://github.com/chamilo/chamilo-lms/commit/402025eeedfd0004ce919cc602e9f0ee158e67b8) and [2e9296832480a876f0391b4f6dfe184497433d52](https://github.com/chamilo/chamilo-lms/commit/2e9296832480a876f0391b4f6dfe184497433d52) |
| 20231219 | v2.4 | v1.11.26 | [386d8cd44656fcb2ee4213f4394af4e8a5480f0f](https://github.com/chamilo/chamilo-lms/commit/386d8cd44656fcb2ee4213f4394af4e8a5480f0f) and [7e4d11f5d4bd0989440a37630faba34da0365e7b](https://github.com/chamilo/chamilo-lms/commit/7e4d11f5d4bd0989440a37630faba34da0365e7b) |
| 20231113 | v2.3 | v1.11.26 | [3ecb3e20226ae6f4d828eec21b0cbd71f610feec](https://github.com/chamilo/chamilo-lms/commit/3ecb3e20226ae6f4d828eec21b0cbd71f610feec) |
| 20230925 | v2.2 | v1.11.26 | [e4d8655a614d08e59eca783ce61005e5a082da73](https://github.com/chamilo/chamilo-lms/commit/e4d8655a614d08e59eca783ce61005e5a082da73) |
| 20230919 | v2.1 | v1.11.26 | [2a4008872b200d74d0f136c6db82b40ed28516bc](https://github.com/chamilo/chamilo-lms/commit/2a4008872b200d74d0f136c6db82b40ed28516bc) |
| <20230919 | v2.0 | v1.11.24 | - |