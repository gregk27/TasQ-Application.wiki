The backend is accessible through a REST API, with responses provided in JSON format

General
-------

/status (GET)

/status (GET)
=============

Get the list of supported schools

Parameters
----------

None

Response
--------

**API Response Data**

```js
{
	"status": string		- "Alive" on success
}
```

User Endpoints
--------------

/users/{user} (GET)

/users/{user} (GET)
===================

Get a user by id

Parameters
----------

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">id</td><td colspan="1" class="confluenceTd">path</td><td colspan="1" class="confluenceTd">User's id</td></tr></tbody></table>

Response
--------

On failure, returns error message.

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success
	"user": {					- Payload, undefined on failure
		"id": string,				- Registered user's ID
		"name": string,				- Registered user's name
		"school": string			- Registered user's school's ID
	}
}
```

/users/{user}/courses (GET)

/users/{user}/courses (GET)
===========================

Get courses owned by a user

Parameters
----------

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">id</td><td colspan="1" class="confluenceTd">path</td><td colspan="1" class="confluenceTd">User's id</td></tr></tbody></table>

Response
--------

On failure, returns error message.

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success
	"courses": [				- Payload, undefined on failure 
		{
			"id": string,			- ID of the course
			"name": string,			- Name of the course
			"code": string,			- Course code of the course
			"year": int,			- Academic year of the course
			"term": string,			- Term of the course
			"prof": string,			- Professor teaching the course
			"owner": string,		- ID of the user who maintains the course
			"school": string,		- ID of the course's school 
			"modified": long int	- Unix timestamp the course or it's children were last modified
		}
	]
}
```

### Authentication

/users/register (POST)

/users/register (POST)
======================

Register a new user

Parameters
----------

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">name</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">User's name</td></tr><tr><td colspan="1" class="confluenceTd">email</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">User's email</td></tr><tr><td colspan="1" class="confluenceTd">password</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">User's password</td></tr><tr><td colspan="1" class="confluenceTd">school</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">ID of user's chosen school</td></tr></tbody></table>

Response
--------

On failure, returns error message.

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success
	"user": {					- Payload, undefined on failure
		"id": string,				- Registered user's ID
		"name": string,				- Registered user's name
		"email": string,			- Registered user's email
		"school": string			- Registered user's school's ID,
		"token": string				- Authentication token for the user's session 
	}
}
```

/users/login (POST)

/users/login (POST)
===================

Log in to a user account

Parameters
----------

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">email</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Email being used to log in</td></tr><tr><td colspan="1" class="confluenceTd">password</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Password being used to log in</td></tr></tbody></table>

Response
--------

On success, returns information about logged in user. On failure, returns error message.

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success 
	"user": {				 	- Payload, undefined on failure
		"id": string,				- Registered user's ID
		"name": string,				- Registered user's name
		"email": string,			- Registered user's email
		"school": string			- Registered user's school's ID 
		"token": string				- Authentication token for the user's session 
  }
}
```

### Course Subscriptions

/users/subscriptions/get (GET)

/users/subscriptions/get (GET)
==============================

Get courses subscribed to by a user, can be filtered by date modified

Parameters
----------

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">since</td><td colspan="1" class="confluenceTd">query</td><td colspan="1" class="confluenceTd">Timestamp to ignore courses modified before</td></tr><tr><td colspan="1" class="confluenceTd">token</td><td colspan="1" class="confluenceTd">cookie</td><td colspan="1" class="confluenceTd">Session token to get and authenticate user</td></tr></tbody></table>

Response
--------

List of courses subscribed to by the user

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success 
	"courses": [				- Payload, undefined on failure 
		{
			"id": string,			- ID of the course
			"name": string,			- Name of the course
			"code": string,			- Course code of the course
			"year": int,			- Academic year of the course
			"term": string,			- Term of the course
			"prof": string,			- Professor teaching the course
			"owner": string,		- ID of the user who maintains the course
			"school": string,		- ID of the course's school 
			"modified": long int	- Unix timestamp the course or it's children were last modified
		}
	]
}
```

/users/subscriptions/add (POST)

/users/subscriptions/add (POST)
===============================

Subscribe to a new course

Parameters
----------

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">course</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">ID of the course to subscribe to</td></tr><tr><td colspan="1" class="confluenceTd">token</td><td colspan="1" class="confluenceTd">cookie</td><td colspan="1" class="confluenceTd">Session token to get and authenticate user</td></tr></tbody></table>

Response
--------

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success 
	"subscription": {			- Payload, undefined on failure 
		"user": string,				- ID of the user subscribing
		"course": string			- ID of the course subscribed to
	}
}
```

/users/subscriptions/{course}/remove (POST)

/users/subscriptions/{course}/remove (POST)
===========================================

Unsubscribe from a course

Parameters
----------

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">course</td><td colspan="1" class="confluenceTd">path</td><td colspan="1" class="confluenceTd">ID of the course to unsubscribe from</td></tr><tr><td colspan="1" class="confluenceTd">token</td><td colspan="1" class="confluenceTd">cookie</td><td colspan="1" class="confluenceTd">Session token to get and authenticate user</td></tr></tbody></table>

Response
--------

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string				- Error message on failure, '' on success
}
```

### To-Dos

/users/todos/get (GET)

/users/todos/get (GET)
======================

Get To-Dos for a user

Parameters
----------

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">token</td><td colspan="1" class="confluenceTd">cookie</td><td colspan="1" class="confluenceTd">Session token to authenticate user</td></tr></tbody></table>

Response
--------

List of To-Dos for the user

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success  
	"todos": [					- Payload, undefined on failure
		{
			"id": string,			- ID of the todo
			"user": string,			- ID of the todo's user
			"name": string,			- Name of the todo
			"completed": boolean,	- Todo completion flag
		}
	]
}
```

/users/todos/add (POST)

/users/todos/add (POST)
=======================

Create a To-Do for a user

Parameters
----------

<table class="wrapped relative-table confluenceTable" style="width: 29.2614%;"><colgroup><col style="width: 20.9246%;"><col style="width: 18.9781%;"><col style="width: 60.0973%;"></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">name</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Name of To-Do</td></tr><tr><td colspan="1" class="confluenceTd">token</td><td colspan="1" class="confluenceTd">cookie</td><td colspan="1" class="confluenceTd">Session token to get and authenticate user</td></tr></tbody></table>

Response
--------

On success, created To-Do. On failure error message.

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success  
	"todo": {				 	- Payload, undefined on failure
		"id": string,				- ID of the created todo
		"user": string,				- ID of the todo's user
		"name": string,				- Name of the created todo
		"completed": boolean		- Todo completion flag
	}
}
```

/users/todos/{todo}/modify (POST)

/users/todos/{todo}/modify (POST)
=================================

Modify a To-Do for a user

Parameters
----------

<table class="relative-table wrapped confluenceTable" style="width: 29.2614%;"><colgroup><col style="width: 21.1648%;"><col style="width: 18.9781%;"><col style="width: 59.8571%;"></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">todo</td><td colspan="1" class="confluenceTd">path</td><td colspan="1" class="confluenceTd">ID of target To-Do</td></tr><tr><td colspan="1" class="confluenceTd">name</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Name of To-Do</td></tr><tr><td colspan="1" class="confluenceTd">completed</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Completion state of To-Do</td></tr><tr><td colspan="1" class="confluenceTd">token</td><td colspan="1" class="confluenceTd">cookie</td><td colspan="1" class="confluenceTd">Session token to get and authenticate user</td></tr></tbody></table>

Response
--------

On success, updated To-Do. On failure error message.

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success  
	"todo": {				 	- Payload, undefined on failure
		"id": string,				- ID of the todo
		"user": string,				- ID of the todo's user
		"name": string,				- Updated name of the created todo
		"completed": boolean		- Updated todo completion flag
	}
}
```

/users/todos/{todo}/remove (POST)

/users/todos/{todo}/remove (POST)
=================================

Delete a To-Do for a user

Parameters
----------

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">todo</td><td colspan="1" class="confluenceTd">path</td><td colspan="1" class="confluenceTd">ID of the To-Do to delete</td></tr><tr><td colspan="1" class="confluenceTd">token</td><td colspan="1" class="confluenceTd">cookie</td><td colspan="1" class="confluenceTd">Session token to get and authenticate user</td></tr></tbody></table>

Response
--------

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string				- Error message on failure, '' on success   
}
```

### Reminders

/users/reminders/get (GET)

/users/reminders/get (GET)
==========================

Get reminders for a user

Parameters
----------

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">token</td><td colspan="1" class="confluenceTd">cookie</td><td colspan="1" class="confluenceTd">Session token to get and authenticate user</td></tr></tbody></table>

Response
--------

List of reminders for the user

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success   
	"reminders": [				- Payload, undefined on failure
		{
			"id": string,			- ID of the reminder
			"user": string,			- ID of the reminder's user
			"event": string			- ID of the event the reminder is for
		}
	]
}
```

/users/reminders/add (POST)

/users/reminders/add (POST)
===========================

Create a reminder for a user

Parameters
----------

<table class="relative-table wrapped confluenceTable" style="width: 27.8057%;"><colgroup><col style="width: 16.2978%;"><col style="width: 19.9195%;"><col style="width: 63.7827%;"></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">event</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Event reminder is for</td></tr><tr><td colspan="1" class="confluenceTd">token</td><td colspan="1" class="confluenceTd">cookie</td><td colspan="1" class="confluenceTd">Session token to get and authenticate user</td></tr></tbody></table>

Response
--------

On success, created reminder.

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success   
	"reminder": {				- Payload, undefined on failure
		"id": string,			- ID of the created reminder
		"user": string,			- ID of the reminder's user
		"event": string			- ID of the event the reminder is for
	}
}
```

/users/reminders/{reminder}/remove (POST)

/users/reminders/{reminder}/remove (POST)
=========================================

Delete a reminder for a user

Parameters
----------

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">id</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">ID of the reminder to delete</td></tr><tr><td colspan="1" class="confluenceTd">token</td><td colspan="1" class="confluenceTd">cookie</td><td colspan="1" class="confluenceTd">Session token to get and authenticate user</td></tr></tbody></table>

Response
--------

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string				- Error message on failure, '' on success   
}
```

School Endpoints
----------------

/schools/get (GET)

/schools/get (GET)
==================

Get the list of supported schools

Parameters
----------

None

Response
--------

List of schools in database

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success   
	"schools": [				- Payload, undefined on failure
		{
			"id": string,			- ID of school
			"name": string,			- Name of school
		}
	]
}
```

/schools/{school}/courses/get (GET)

/schools/{school}/courses/get (GET)
===================================

Get courses for a specific school, can also filter by year and term.

Parameters
----------

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th colspan="1" class="confluenceTh">Description</th></tr><tr><td class="confluenceTd">school</td><td class="confluenceTd">path</td><td colspan="1" class="confluenceTd">ID of school to get courses for</td></tr><tr><td class="confluenceTd">year</td><td class="confluenceTd">query</td><td colspan="1" class="confluenceTd">Year of returned courses</td></tr><tr><td class="confluenceTd">term</td><td class="confluenceTd">query</td><td colspan="1" class="confluenceTd">Term of returned courses</td></tr></tbody></table>

Response
--------

List with all courses for specified school

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success   
	"courses": [				- Payload, undefined on failure
		{
			"id": string,			- ID of the course
			"name": string,			- Name of the course
			"code": string,			- Course code of the course
			"year": int,			- Academic year of the course
			"term": string,			- Term of the course
			"prof": string,			- Professor teaching the course
			"owner": string,		- ID of the user who maintains the course
			"school": string,		- ID of the course's school 
			"modified": long int	- Unix timestamp the course or it's children were last modified 
		}
	]
}
```

Course Endpoints
----------------

/courses/add (POST)

/courses/add (POST)
===================

Create a new course

Parameters
----------

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">name</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Name of course</td></tr><tr><td colspan="1" class="confluenceTd">code</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Course code</td></tr><tr><td colspan="1" class="confluenceTd">year</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Course's academic year</td></tr><tr><td colspan="1" class="confluenceTd">term</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Course term, one of 'Wint', 'Spri', 'Summ', 'Fall'</td></tr><tr><td colspan="1" class="confluenceTd">prof</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Course professor</td></tr><tr><td colspan="1" class="confluenceTd">owner</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">ID of user creating course</td></tr><tr><td colspan="1" class="confluenceTd">school</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">ID of course's school</td></tr><tr><td colspan="1" class="confluenceTd">token</td><td colspan="1" class="confluenceTd">cookie</td><td colspan="1" class="confluenceTd">Session token to authenticate user</td></tr></tbody></table>

Response
--------

On success, returns information about created course. On failure, returns error message.

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success   
	"course": {					- Payload, undefined on failure
		"id": string,				- ID of the created course
		"name": string,				- Name of the course
		"code": string,				- Course code of the course
		"year": int,				- Academic year of the course
		"term": string,				- Term of the course
		"prof": string,				- Professor teaching the course
		"owner": string,			- ID of the user who maintains the course
		"school": string,			- ID of the course's school 
		"modified": long int		- Unix timestamp the course or it's children were last modified   
	}
}
```

/courses/{course}/modify (POST)

/courses/{course}/modify (POST)
===============================

Modify an existing course

Parameters
----------

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">course</td><td colspan="1" class="confluenceTd">path</td><td colspan="1" class="confluenceTd">ID of target course</td></tr><tr><td colspan="1" class="confluenceTd">name</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Name of course</td></tr><tr><td colspan="1" class="confluenceTd">code</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Course code</td></tr><tr><td colspan="1" class="confluenceTd">year</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Course's academic year</td></tr><tr><td colspan="1" class="confluenceTd">term</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Course term, one of 'Wint', 'Spri', 'Summ', 'Fall'</td></tr><tr><td colspan="1" class="confluenceTd">prof</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Course professor</td></tr><tr><td colspan="1" class="confluenceTd">school</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">ID of course's school</td></tr><tr><td colspan="1" class="confluenceTd">token</td><td colspan="1" class="confluenceTd">cookie</td><td colspan="1" class="confluenceTd">Session token to authenticate user</td></tr></tbody></table>

Response
--------

On success, returns updated course. On failure, returns error message.

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success   
	"course": {					- Payload, undefined on failure
		"id": string,				- ID of the course
		"name": string,				- Updated name of the course
		"code": string,				- Updated course code
		"year": int,				- Updated academic year of the course
		"term": string,				- Updated term of the course
		"prof": string,				- Updated professor teaching the course
 		"owner": string,			- ID of the user who maintains the course
 		"school": string,			- Updated ID of the course's school 
		"modified": long int		- Unix timestamp the course or it's children were last modified   
	}
}
```

/courses/{course}/remove (POST)

/courses/{course}/remove (POST)
===============================

Delete a existing course

Parameters
----------

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">course</td><td colspan="1" class="confluenceTd">path</td><td colspan="1" class="confluenceTd">ID of target course</td></tr><tr><td class="confluenceTd">token</td><td class="confluenceTd">cookie</td><td class="confluenceTd">Session token to authenticate user</td></tr></tbody></table>

Response
--------

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success   
}
```

### Course Events

/courses/{course}/events/get (GET)

/courses/{course}/events/get (GET)
==================================

Get events corresponding to a course

Parameters
----------

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">course</td><td colspan="1" class="confluenceTd">path</td><td colspan="1" class="confluenceTd">ID of target course</td></tr></tbody></table>

Response
--------

List of events corresponding to the course

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success   
	"events": [					- Payload, undefined on failure
		{
			"id": string,			- ID of the event
			"course": string,		- ID of the event's course
			"name": string,			- Name of the event
			"type": string,			- Type of event
			"weight": int,			- Grade weight of event
			"datetime": long int,	- Unix timestamp of event start
			"endDate": long int,	- Unix timestamp of event ending
			"weekly": boolean		- Flag to indicate if the event occurs each week
		}
	]
}
```

/courses/{course}/events/add (POST)

/courses/{course}/events/add (POST)
===================================

Create an event for a course

Parameters
----------

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">course</td><td colspan="1" class="confluenceTd">path</td><td colspan="1" class="confluenceTd">ID of target course</td></tr><tr><td colspan="1" class="confluenceTd">name</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Name of the event</td></tr><tr><td colspan="1" class="confluenceTd">type</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Type of event, one of <span style="color: rgb(23,43,77);">"LECTURE", "TUTORIAL", "LAB", "TEST", "QUIZ", or "ASSIGNMENT"</span></td></tr><tr><td colspan="1" class="confluenceTd"><p>weight</p></td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd"><p>Grade weight in course</p></td></tr><tr><td colspan="1" class="confluenceTd">datetime</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd"><p>Date/time of event, as unix timestamp</p></td></tr><tr><td colspan="1" class="confluenceTd">endDate</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd"><p>Date/time of event end, as unix timestamp or omitted for instantaneous events</p></td></tr><tr><td colspan="1" class="confluenceTd">weekly</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd"><p>True/False indicating if event should be repeated weekly</p></td></tr><tr><td colspan="1" class="confluenceTd">token</td><td colspan="1" class="confluenceTd">cookie</td><td colspan="1" class="confluenceTd">Session token to authenticate user</td></tr></tbody></table>

Response
--------

On success, returns created event. On failure, returns error message.

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success   
	"event": {					- Payload, undefined on failure
		"id": string,				- ID of the created event
		"course": string,			- ID of the event's course
		"name": string,				- Name of the event
		"type": string,				- Type of event
		"weight": int,				- Grade weight of event
		"datetime": long int,		- Unix timestamp of event start
		"endDate": long int,		- Unix timestamp of event ending
		"weekly": boolean			- Flag to indicate if the event occurs each week
	}
}
```

/courses/{course}/events/{event}/modify (POST)

/courses/{course}/events/{event}/modify (POST)
==============================================

Modify an event for a course

Parameters
----------

<table class="wrapped confluenceTable"><colgroup><col><col><col></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">course</td><td colspan="1" class="confluenceTd">path</td><td colspan="1" class="confluenceTd">ID of target course</td></tr><tr><td colspan="1" class="confluenceTd">event</td><td colspan="1" class="confluenceTd">path</td><td colspan="1" class="confluenceTd">ID of target event</td></tr><tr><td colspan="1" class="confluenceTd">name</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Name of the event</td></tr><tr><td colspan="1" class="confluenceTd">type</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd">Type of event, one of <span style="color: rgb(23,43,77);">"LECTURE", "TUTORIAL", "LAB", "TEST", "QUIZ", or "ASSIGNMENT"</span></td></tr><tr><td colspan="1" class="confluenceTd"><p>weight</p></td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd"><p>Grade weight in course</p></td></tr><tr><td colspan="1" class="confluenceTd">datetime</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd"><p>Date/time of event, as unix timestamp</p></td></tr><tr><td colspan="1" class="confluenceTd">endDate</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd"><p>Date/time of event end, as unix timestamp or omitted for instantaneous events</p></td></tr><tr><td colspan="1" class="confluenceTd">weekly</td><td colspan="1" class="confluenceTd">post</td><td colspan="1" class="confluenceTd"><p>True/False indicating if event should be repeated weekly</p></td></tr><tr><td colspan="1" class="confluenceTd">token</td><td colspan="1" class="confluenceTd">cookie</td><td colspan="1" class="confluenceTd">Session token to authenticate user</td></tr></tbody></table>

Response
--------

On success, returns modified event. On failure, returns error message.

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string,			- Error message on failure, '' on success   
	"event": {					- Payload, undefined on failure
		"id": string,				- ID of the event
		"course": string,			- ID of the event's course
		"name": string,				- Updated name of the event
		"type": string,				- Updated type of event
		"weight": int,				- Updated grade weight of event
		"datetime": long int,		- Updated unix timestamp of event start
		"endDate": long int,		- Updated unix timestamp of event ending
		"weekly": boolean			- Updated flag to indicate if the event occurs each week
	}
}
```

/courses/{course}/events/{event}/remove (POST)

/courses/{course}/events/{event}/remove (POST)
==============================================

Delete and event from a course

Parameters
----------

<table class="relative-table wrapped confluenceTable" style="width: 29.1193%;"><colgroup><col style="width: 15.1589%;"><col style="width: 19.0709%;"><col style="width: 65.7702%;"></colgroup><tbody><tr><th class="confluenceTh">Name</th><th class="confluenceTh">Location</th><th class="confluenceTh">Description</th></tr><tr><td colspan="1" class="confluenceTd">course</td><td colspan="1" class="confluenceTd">path</td><td colspan="1" class="confluenceTd">ID of target course</td></tr><tr><td colspan="1" class="confluenceTd">event</td><td colspan="1" class="confluenceTd">path</td><td colspan="1" class="confluenceTd">ID of event to delete&nbsp;</td></tr><tr><td colspan="1" class="confluenceTd">token</td><td colspan="1" class="confluenceTd">cookie</td><td colspan="1" class="confluenceTd">Session token to authenticate user</td></tr></tbody></table>

Response
--------

**API Response Data**

```js
{
	"success": bool,			- True on success, otherwise false
	"error": string 			- Error message on failure, '' on success   
}
```