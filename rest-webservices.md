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

# Existing web services

## gcm_id

Google Cloud Messaging was the name of the Google service allowing for notifications to be sent to the user's mobile app. This is only useful for mobile devices and should be ignored otherwise.

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## user_messages

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## user_message_read

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## user_message_unread

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## user_courses

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## course_info

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## course_descriptions

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## course_documents

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## course_announcements

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## course_announcement

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## course_agenda

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## course_notebooks

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## course_forumcategories

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## course_forum

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## course_forumthread

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## user_profile

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## course_learnpaths

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## course_learnpath

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## save_course

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## save_user

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## subscribe_user_to_course

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## add_campus

<table>
<tr><th>Key</th><th>Value</th></tr>
<tr><td>action</td><td></td></tr>
<tr><td>username</td><td></td></tr>
<tr><td>api_key</td><td></td></tr>
<tr><td></td><td></td></tr>
</table>

## edit_campus

## delete_campus

## save_session

## get_users

## get_courses

## add_courses_session

## add_users_session

## save_forum_post

## user_sessions

## save_user_message

## message_users

## save_course_notebook

## save_forum_thread

