# REST Web Services

This is a non-exhaustive list of available web services using the REST protocol.
If you want the exact list, check the main/webservices/api/v2.php script. Constants of the Rest class are defined in the class itself at main/inc/lib/webservices/Rest.php

## Calling procedure
You are expected to format your requests using JSON encode on a hash (called 'hash') containing the following array of parameters at a minimum:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>The service function you are calling</td></tr>
<tr><td>username</td><td>The username of the user, as defined by Chamilo</td></tr>
<tr><td>api_key</td><td>A secret key specific to that user (the first time, you must generate this key by calling the "authenticate" action with a username and a *password*</td></tr>
<tr><td>course</td><td>(optional) The internal ID of the course</td></tr>
<tr><td>session</td><td>(optional) The internal ID of the session</td></tr>
<tr><td><i>other</i></td><td>Whatever that specific action requires as additional parameter</td></tr>
</table>

Let it be noted, however, that additional parameters are usually sent directly as POST parameters rather than inside the REQUEST['hash']. We indicate below whenever a parameter has to be sent specifically through a particular HTTP method.

## Responses

Responses are sent in a JSON encoded array (with the PHP option "JSON_PRETTY_PRINT").
If an error occured, the array will generally contain an 'error' entry set to true, and a 'message' entry containing the error message (not an error code) sent in the default platform language.
If the call could be processed without error, then a 'data' entry containing another array of data is returned.

## Experimental services

Some services have been marked as experimental. These work, but we don't recommend their use as their name and some of their parameters might still change in the future (to improve understandability and/or security).

# Existing web services

## authenticate

This is the first service to be called when using Chamilo REST Web Services, as you need an api_key for the other services.
Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>authenticate</td></tr>
<tr><td>username</td><td>The username of the user launching the service (whom has the necessary permissions). Usually, that's you, i.e. <i>jperry</i></td></tr>
<tr><td>password</td><td>Your password</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>url</td><td>The official URL of the Chamilo installation, just in case (for subsequent calls)</td></tr>
<tr><td>apiKey</td><td>The API key you will need for later calls. We're sorry we didn't name it api_key. It should have been.</td></tr>
<tr><td>gcmSenderId</td><td>For mobile app notifications. Ignore if not on a mobile app.</td></tr>
</table>

## gcm_id

Google Cloud Messaging was the name of the Google service allowing for notifications to be sent to the user's mobile app. Send your GCM registration ID to save it in Chamilo. This is only useful for mobile devices and should be ignored otherwise.

Call:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>gcm_id</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>registration_id</td><td></td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr>status<td></td><td>true</td></tr>
</table>

## user_messages

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>last (POST)</td><td>The ID of the last user message that was read. Defaults to 0 to start from the first message.</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of messages details. See <a href="https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L194">https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L194</a></td></tr>
</table>

## user_message_read

Mark a specific message (in the social network interface) as read.

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>user_message_read</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>messages (POST)</td><td>A list of IDs for the messages to update</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array indexed on message ID with the status of the change (boolean true on success, false on failure)</td></tr>
</table>

## user_message_unread

Mark a specific message (in the social network interface) as "unread".

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>user_message_unread</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>messages (POST)</td><td>A list of IDs for the messages to update</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array indexed on message ID with the status of the change (boolean true on success, false on failure)</td></tr>
</table>

## user_courses

Get a list of courses of the user calling this service.

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>user_courses</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of courses. See <a href="https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L235">https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L235</a></td></tr>
</table>

## course_info

Get information about one course in particular

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>course_info</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>course</td><td>The internal course ID of a course in Chamilo (which you can get through user_courses, for example)</td></tr>
<tr><td>session</td><td>Optional: the internal ID of the session from which we want the info (the available tools, mainly)</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of courses information. See <a href="https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L263">https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L263</a></td></tr>
</table>

## course_descriptions

Get descriptions for a given course (from the "course description" tool).
This service is not "session-aware" at this time.

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>course_descriptions</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>course</td><td>Internal ID of the course in Chamilo</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of course descriptions. See <a href="https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L294">https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L294</a></td></tr>
</table>

## course_documents

Get the list of documents in the given course.

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>course_documents</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>course</td><td>Internal ID of the course in Chamilo</td></tr>
<tr><td>session</td><td>Optional: the internal ID of the session from which we want the documents</td></tr>
<tr><td>dir_id (POST)</td><td>Optional: an ID of a specific directory to filter those documents</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of documents information. See <a href="https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L356">https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L356</a></td></tr>
</table>

## course_announcements

Get the announcements published in the given course.

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>course_announcements</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>course</td><td>Internal ID of the course in Chamilo</td></tr>
<tr><td>session</td><td>Optional: the internal ID of the session from which we want the documents</td></tr></table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of announcements. See <a href="https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L408">https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L408</a></td></tr>
</table>

## course_announcement

Get one specific course announcement

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>course_announcement</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>course</td><td>Internal ID of the course in Chamilo</td></tr>
<tr><td>session</td><td>Optional: the internal ID of the session</td></tr>
<tr><td>announcement (POST)</td><td>Internal ID of the announcement</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of information about the announcement. See <a href="https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L441">https://github.com/chamilo/chamilo-lms/blob/9a19398aeedf6a8f9df09103e800d317102cb351/main/inc/lib/webservices/Rest.php#L441</a></td></tr>
</table>

## course_agenda

Get the list of calendar events from inside the given course.

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>course_agenda</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>course</td><td>Internal ID of the course in Chamilo</td></tr>
<tr><td>session</td><td>Optional: the internal ID of the session</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of events. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L501">https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L501</a></td></tr>
</table>

## course_notebooks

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
<tr><td>data</td><td>An array of notebooks. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L529">https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L529</a></td></tr>
</table>

## course_forumcategories

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>course_forumcategories</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>course</td><td>Internal ID of the course in Chamilo</td></tr>
<tr><td>session</td><td>Optional: the internal ID of the session</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>A list of forum categories. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L601">https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L601</a></td></tr>
</table>

## course_forum

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>course_forum</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>course</td><td>Internal ID of the course in Chamilo</td></tr>
<tr><td>session</td><td>Optional: the internal ID of the session</td></tr>
<tr><td>forum (POST)</td><td>The ID of a specific forum in the course</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>A mixed array with information about the forum and its threads. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L633">https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L633</a> and following lines</td></tr>
</table>

## course_forumthread

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>course_forumthread</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>course</td><td>Internal ID of the course in Chamilo</td></tr>
<tr><td>session</td><td>Optional: the internal ID of the session</td></tr>
<tr><td>forum (POST)</td><td>The internal ID of the forum</td></tr>
<tr><td>thread (POST)</td><td>The internal ID of the thread</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>A mixed array with information about the thread and a list of posts inside that thread. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L670">https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L670</a> and following lines</td></tr>
</table>

## user_profile

Get information about your user profile (not the right service to get information from another user).

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>user_profile</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of user profile information. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L702">https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L702</a></td></tr>
</table>

## course_learnpaths

Get a list of learning paths inside a specific course.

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
<tr><td>data</td><td>A list of learning paths categories from the course, containing lists of learning paths. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L811">https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L811</a></td></tr>
</table>

## course_learnpath

Get redirected to a specific learning path (through a _Location_ header).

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

## save_course (experimental)

Create a new empty course.

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>save_course</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>id_campus (POST)</td><td>The ID of the URL if multi-URL campus. Defaults to 1 (which is the right one if not using multi-URL)</td></tr>
<tr><td>title (POST)</td><td>(string) The title of the course</td></tr>
<tr><td>wanted_code (POST)</td><td>(string) The code expected for the course (unique, so if a conflict occurs, Chamilo will try to generate a variation of that code)</td></tr>
<tr><td>disk_quota (POST)</td><td>The maximum size of the course documents, expressed in *bytes*!!! (not MB)</td></tr>
<tr><td>visibility (POST)</td><td>A visibility status (from 0 to 4). See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/api.lib.php#L61">https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/api.lib.php#L61</a></td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of results and course info. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L1180">https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L1180</a></td></tr>
</table>

## save_user (experimental)

Create a new user.

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>save_user</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>firstname (POST)</td><td></td></tr>
<tr><td>lastname (POST)</td><td></td></tr>
<tr><td>status (POST)</td><td>See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/api.lib.php#L28">https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/api.lib.php#L28</a></td><tr><td>email</td><td></td></tr>
<tr><td>loginname (POST)</td><td>The desired username</td></tr>
<tr><td>password (POST)</td><td></td></tr>
<tr><td>original_user_id_name (POST)</td><td>If this user exists in the calling system, Chamilo can keep it as a field named with a given key. This is the name of the key.</td></tr>
<tr><td>original_user_id_value (POST)</td><td>This is the value of the user ID in the external system (see previous line)</td></tr>
<tr><td>extra (POST)</td><td>Optional: An array of extra fields ('field_name' => ..., 'field_value' => ...)</td></tr>
<tr><td>language (POST)</td><td>The English name of the language of the user (english, french, spanish, etc) as a string</td></tr>
<tr><td>phone (POST)</td><td>Optional: The phone number</td></tr>
<tr><td>expiration_date (POST)</td><td></td></tr>
</tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>The user ID (in an array) if successful. 0 (in an array) otherwise</td></tr>
</table>

## subscribe_user_to_course (experimental)

Subscribe a given user to a given course.

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>subscribe_user_to_course</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>course_id (POST)</td><td>Internal (int) ID of the course to subscribe to</td></tr>
<tr><td>course_code (POST)</td><td>Optional: Code (string) of the course (retrieved from the course ID if not provided)</td></tr>
<tr><td>user_id (POST)</td><td>Internal (int) ID of the user to subscribe</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>Array containing the boolean value <i>true</i> on success, <i>false</i> on failure</td></tr>
</table>

## add_campus (experimental)

Add an additional URL to a multi-URL setup.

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
<tr><td>data</td><td>Array containing a success status and an 'id_campus' field with the ID of the new URL. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L1180">https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L1180</a></td></tr>
</table>

## edit_campus (experimental)

Edit the information for one existing URL in a multi-URL setup.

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

## delete_campus (experimental)

Delete an existing URL in a multi-URL setup. Very dangerous service to use!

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

## save_session (experimental)

Create a new session.

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>save_session</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>name (POST)</td><td>The name of the session</td></tr>
<tr><td>coach_username (POST)</td><td>The username (string) of the user to be considered a general coach for the session</td></tr>
<tr><td>access_start_date (POST)</td><td>Date of start of access (used for all dates). Format: yyyy-mm-dd hh:ii:ss</td></tr>
<tr><td>access_end_date (POST)</td><td>Date of end of access (used for all dates). Format: yyyy-mm-dd hh:ii:ss</td></tr>
<tr><td>description (POST)</td><td>The session description (rarely used except in sessions catalogue)</td></tr>
<tr><td>id_campus (POST)</td><td>Optional: internal (int) ID of the URL, if in a multi-URL setup and we do not create the session in the default URL</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>Array of results. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L1180">https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L1180</a></td></tr>
</table>

## get_users (experimental)

Get a list of users' id, firstname, lastname and e-mail. Filtered by status (you must provide a status, or "role", if you prefer).

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>get_users</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>id_campus (POST)</td><td>Optional: Internal (int) ID of the URL if in multi-URL setup</td></tr>
<tr><td>status (POST)</td><td></td>Required: role of users you want. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/api.lib.php#L28">https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/api.lib.php#L28</a></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>List of basic user info. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L1180">https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L1180</a></td></tr>
</table>

## get_courses (experimental)

Get a list of all the courses of the given URL (if multi-URL setup).

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>get_courses</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>id_campus (POST)</td><td>Internal (int) ID of the URL (use "1" if you don't know)</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>Array of courses, very close to a pure image of a database row.</td></tr>
</table>

## add_courses_session (experimental)

Add some courses to the given session. Warning: courses not given in the list and already present in the session will be *removed* from the session (with possibly dramatic consequences).

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>add_courses_session</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>id_session (POST)</td><td>The internal (int) ID of the session to add the courses to</td></tr>
<tr><td>list_courses (POST)</td><td>An array of internal course IDs that we want to add to the session.</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of results. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L1180">https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L1180</a></td></tr>
</table>

## add_users_session (experimental)

Subscribe users to the given session.

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>add_users_session</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>id_session (POST)</td><td>Internal (int) ID of the session to add users to</td></tr>
<tr><td>list_users (POST)</td><td>An array of users (int) IDs</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>Array with status (currently only returns true)</td></tr>
</table>

## save_forum_post (experimental)

Add a forum post to a given forum (sessions not supported at this time).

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

## user_sessions (experimental)

Get the list of sessions of the current user

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>user_sessions</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array of session categories, sessions and courses inside those sessions. See <a href="https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L1180">https://github.com/chamilo/chamilo-lms/blob/1.11.x/main/inc/lib/webservices/Rest.php#L1180</a></td></tr>
</table>

## save_user_message (experimental)

Send an internal message from the current user.

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td>save_user_message</td></tr>
<tr><td>username</td><td>Your username, i.e. <i>jperry</i></td></tr>
<tr><td>api_key</td><td>The apiKey you received from the call to <i>authenticate</i></td></tr>
<tr><td>receivers (POST)</td><td>Array of internal user IDs for the users we want to send the message to</td></tr>
<tr><td>subject (POST)</td><td>(string)</td></tr>
<tr><td>text (POST)</td><td>(string)</td></tr>
</table>

Response:
<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>data</td><td>An array with the 'sent' index (currently always true)</td></tr>
</table>

## message_users (experimental)

Get users to whom the current user is allowed to send internal messages.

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

## save_course_notebook (experimental)

Add a notebook entry in the given course/session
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

## save_forum_thread (experimental)

Add a forum thread in the given forum.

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
