User

User
====

The user model represents a registered user

SQL Table
---------

**Name:** users

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col><col></colgroup><tbody><tr><th class="confluenceTh"><p>Field</p></th><th class="confluenceTh"><p>Type</p></th><th class="confluenceTh"><p>Null</p></th><th class="confluenceTh"><p>Key</p></th><th class="confluenceTh"><p>Default</p></th><th class="confluenceTh"><p>Description</p></th></tr><tr><td class="confluenceTd"><p>id</p></td><td class="confluenceTd"><p>varchar(36)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p>PRI</p></td><td class="confluenceTd"><p>uuid()</p></td><td class="confluenceTd"><p>Unique ID</p></td></tr><tr><td class="confluenceTd"><p>name</p></td><td class="confluenceTd"><p>varchar(50)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p>UNI</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>User's Name</p></td></tr><tr><td colspan="1" class="confluenceTd">email</td><td colspan="1" class="confluenceTd">varchar(254)</td><td colspan="1" class="confluenceTd">NO</td><td colspan="1" class="confluenceTd">UNI</td><td colspan="1" class="confluenceTd"><br></td><td colspan="1" class="confluenceTd">User's Email</td></tr><tr><td class="confluenceTd"><p>pass</p></td><td class="confluenceTd"><p>varchar(60)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>Salted+Hashed Password</p></td></tr><tr><td class="confluenceTd"><p>school</p></td><td class="confluenceTd"><p>varchar(36)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p>schools(id); UC/DR</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>User's school</p></td></tr></tbody></table>

**Creation Statement**  Expand source

```sql
CREATE TABLE `users` (
    `id`      VARCHAR(36) PRIMARY KEY DEFAULT (uuid())
                COMMENT 'Unique ID',
    `name`    VARCHAR(50) NOT NULL
                COMMENT 'User\'s Name',
    `email`   VARCHAR(254) NOT NULL
                COMMENT 'User\'s Email', 
    `pass`    VARCHAR(60) NOT NULL
                COMMENT 'Salted+Hashed Password',
    `school`  VARCHAR(36) NOT NULL
                COMMENT 'User\'s school',
    
    FOREIGN KEY (`school`)
                   REFERENCES `schools`(`id`)
                   ON UPDATE CASCADE ON DELETE RESTRICT
);
```

School

School
======

The school model represents a supported school

SQL Table
---------

**Name:** schools

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col><col></colgroup><tbody><tr><th class="confluenceTh"><p>Field</p></th><th class="confluenceTh"><p>Type</p></th><th class="confluenceTh"><p>Null</p></th><th class="confluenceTh"><p>Key</p></th><th class="confluenceTh"><p>Default</p></th><th class="confluenceTh"><p>Description</p></th></tr><tr><td class="confluenceTd"><p>id</p></td><td class="confluenceTd"><p>varchar(36)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p>PRI</p></td><td class="confluenceTd"><p>uuid()</p></td><td class="confluenceTd"><p>Unique ID</p></td></tr><tr><td class="confluenceTd"><p>name</p></td><td class="confluenceTd"><p>varchar(64)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>School's Name</p></td></tr></tbody></table>

**Creation Statement**  Expand source

```sql
CREATE TABLE `schools` (
    `id`      VARCHAR(36) PRIMARY KEY DEFAULT (uuid())
                COMMENT 'Unique ID',
    `name`    VARCHAR(64) NOT NULL
                COMMENT 'School\'s Name' 
);
```

Course

Course
======

The course model represents an uploaded course

SQL Table
---------

**Name:** courses

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col><col></colgroup><tbody><tr><th class="confluenceTh"><p>Field</p></th><th class="confluenceTh"><p>Type</p></th><th class="confluenceTh"><p>Null</p></th><th class="confluenceTh"><p>Key</p></th><th class="confluenceTh"><p>Default</p></th><th class="confluenceTh"><p>Description</p></th></tr><tr><td class="confluenceTd"><p>id</p></td><td class="confluenceTd"><p>varchar(36)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p>PRI</p></td><td class="confluenceTd"><p>uuid()</p></td><td class="confluenceTd"><p>Unique ID</p></td></tr><tr><td colspan="1" class="confluenceTd">name</td><td colspan="1" class="confluenceTd">varchar(64)</td><td colspan="1" class="confluenceTd">NO</td><td colspan="1" class="confluenceTd"><br></td><td colspan="1" class="confluenceTd"><br></td><td colspan="1" class="confluenceTd">Course name</td></tr><tr><td colspan="1" class="confluenceTd">code</td><td colspan="1" class="confluenceTd">varchar(16)</td><td colspan="1" class="confluenceTd">NO</td><td colspan="1" class="confluenceTd"><br></td><td colspan="1" class="confluenceTd"><br></td><td colspan="1" class="confluenceTd">Course code</td></tr><tr><td colspan="1" class="confluenceTd">year</td><td colspan="1" class="confluenceTd">year</td><td colspan="1" class="confluenceTd">NO</td><td colspan="1" class="confluenceTd"><br></td><td colspan="1" class="confluenceTd">now()</td><td colspan="1" class="confluenceTd">Academic year</td></tr><tr><td colspan="1" class="confluenceTd">term</td><td colspan="1" class="confluenceTd">enum('Wint', 'Spri', 'Summ', 'Fall')</td><td colspan="1" class="confluenceTd">NO</td><td colspan="1" class="confluenceTd"><br></td><td colspan="1" class="confluenceTd"><br></td><td colspan="1" class="confluenceTd">Course term</td></tr><tr><td colspan="1" class="confluenceTd">prof</td><td colspan="1" class="confluenceTd">varchar(32)</td><td colspan="1" class="confluenceTd">NO</td><td colspan="1" class="confluenceTd"><br></td><td colspan="1" class="confluenceTd">''</td><td colspan="1" class="confluenceTd">Course professor</td></tr><tr><td class="confluenceTd"><p>owner</p></td><td class="confluenceTd"><p>varchar(36)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p>users(id); UC/DR</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>User who created/maintains course information</p></td></tr><tr><td class="confluenceTd"><p>school</p></td><td class="confluenceTd"><p>varchar(36)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p>schools(id); UC/DR</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>School course is at</p></td></tr><tr><td colspan="1" class="confluenceTd">modified</td><td colspan="1" class="confluenceTd">datetime</td><td colspan="1" class="confluenceTd">NO</td><td colspan="1" class="confluenceTd"><br></td><td colspan="1" class="confluenceTd">CURRENT_TIMESTAMP</td><td colspan="1" class="confluenceTd">Date and time of last modification, updates on changes to connected events</td></tr></tbody></table>

To prevent duplicate entries for a course by a user, the combination of code, owner, year, and term must be unique.

**Creation Statement**  Expand source

```sql
CREATE TABLE `courses` (
    `id`      VARCHAR(36) PRIMARY KEY DEFAULT (uuid())
                COMMENT 'Unique ID',
    `name`    VARCHAR(64) NOT NULL
                COMMENT 'Course name', 
    `code`    VARCHAR(16) NOT NULL
                COMMENT 'Course code', 
	`year`	  YEAR NOT NULL
				COMMENT 'Academic year',
	`term`    ENUM('Wint', 'Spri', 'Summ', 'Fall') NOT NULL
				COMMENT 'Course term',
    `prof`    VARCHAR(32) NOT NULL
                COMMENT 'Course professor',      
	`owner`   VARCHAR(36) NOT NULL
                COMMENT 'User who created/maintains course information',
    `school`  VARCHAR(36) NOT NULL
                COMMENT 'School course is at',
	`modified` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
				COMMENT 'Date and time of last modification, updates on changes to connected events', 

    -- User can only have one entry for each course, to prevent accidental duplicates
    UNIQUE (`code`, `owner`, `year`, `term`),

    FOREIGN KEY (`owner`)
                   REFERENCES `profiles`(`id`)
                   ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (`school`)
                   REFERENCES `schools`(`id`)
                   ON UPDATE CASCADE ON DELETE RESTRICT
);

-- Configure updating for modified, should be run after creation of events table
CREATE TRIGGER `course_mod_ins` AFTER INSERT on `events`
	FOR EACH ROW UPDATE courses SET modified=CURRENT_TIMESTAMP WHERE `id`=NEW.`course`;
CREATE TRIGGER `course_mod_upd` AFTER UPDATE on `events`
	FOR EACH ROW UPDATE courses SET modified=CURRENT_TIMESTAMP WHERE `id`=NEW.`course`;
CREATE TRIGGER `course_mod_del` AFTER DELETE on `events`
	FOR EACH ROW UPDATE courses SET modified=CURRENT_TIMESTAMP WHERE `id`=OLD.`course`;
```

Subscription

Subscription
------------

The subscription model represents a subscription to a course by a user

**This table is not reflected in the application**

SQL Table
---------

**Name:** subscriptions

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col><col></colgroup><tbody><tr><th class="confluenceTh"><p>Field</p></th><th class="confluenceTh"><p>Type</p></th><th class="confluenceTh"><p>Null</p></th><th class="confluenceTh"><p>Key</p></th><th class="confluenceTh"><p>Default</p></th><th class="confluenceTh"><p>Description</p></th></tr><tr><td class="confluenceTd"><p>user</p></td><td class="confluenceTd"><p>varchar(36)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p>users(id); UC/DC</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>The user subscribed to the course</p></td></tr><tr><td class="confluenceTd"><p>course</p></td><td class="confluenceTd"><p>varchar(36)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p>courses(id); UC/DR</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>The course the user is subscribed to</p></td></tr></tbody></table>

Primary key is hybrid key with user and course

**Creation Statement**  Expand source

```sql
CREATE TABLE `subscriptions` (
    `user`    VARCHAR(36) NOT NULL
                COMMENT 'The user subscribed to the course',
    `course`  VARCHAR(36) NOT NULL
                COMMENT 'The course the user is subscribed to',

    PRIMARY KEY (`user`, `course`),

    FOREIGN KEY (`user`)
                   REFERENCES `users`(`id`)
                   ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (`course`)
                   REFERENCES `courses`(`id`)
                   ON UPDATE CASCADE ON DELETE RESTRICT
);
```

Event

Event
=====

The event model represents an event or assignment

SQL Table
---------

**Name:** events

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col><col></colgroup><tbody><tr><th class="confluenceTh"><p>Field</p></th><th class="confluenceTh"><p>Type</p></th><th class="confluenceTh"><p>Null</p></th><th class="confluenceTh"><p>Key</p></th><th class="confluenceTh"><p>Default</p></th><th class="confluenceTh"><p>Description</p></th></tr><tr><td class="confluenceTd"><p>id</p></td><td class="confluenceTd"><p>varchar(36)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p>PRI</p></td><td class="confluenceTd"><p>uuid()</p></td><td class="confluenceTd"><p>Unique ID</p></td></tr><tr><td class="confluenceTd"><p>course</p></td><td class="confluenceTd"><p>varchar(36)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p>courses(id); UD/DC</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>Course the event is for</p></td></tr><tr><td class="confluenceTd"><p>name</p></td><td class="confluenceTd"><p>varchar(64)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>Name of the event</p></td></tr><tr><td class="confluenceTd"><p>type</p></td><td class="confluenceTd"><p>enum('LECTURE','TUTORIAL','LAB','TEST','QUIZ','ASSIGNMENT')</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>Type of event</p></td></tr><tr><td class="confluenceTd"><p>weight</p></td><td class="confluenceTd"><p>int</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>0</p></td><td class="confluenceTd"><p>Grade weight in course</p></td></tr><tr><td class="confluenceTd"><p>datetime</p></td><td class="confluenceTd"><p>datetime</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>Date/time of event</p></td></tr><tr><td class="confluenceTd"><p>endDate</p></td><td class="confluenceTd"><p>datetime</p></td><td class="confluenceTd"><p>YES</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>NULL</p></td><td class="confluenceTd"><p>Date/time of event end</p></td></tr><tr><td class="confluenceTd"><p>weekly</p></td><td class="confluenceTd"><p>boolean</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>FALSE</p></td><td class="confluenceTd"><p>If true event will be repeated weekly</p></td></tr></tbody></table>

**Creation Statement**  Expand source

```sql
CREATE TABLE `events` (
    `id`      VARCHAR(36) PRIMARY KEY DEFAULT (uuid()),
    `course`  VARCHAR(36) NOT NULL,
    `name`    VARCHAR(64) NOT NULL,
    `type`    ENUM('LECTURE', 'TUTORIAL', 'LAB', 'TEST', 'QUIZ', 'ASSIGNMENT') NOT NULL,
    `weight`  INT NOT NULL DEFAULT 0,
    `datetime` DATETIME NOT NULL,
    `endDate` datetime,
    `weekly`  BOOL NOT NULL DEFAULT FALSE, 

    FOREIGN KEY (`course`)
                    REFERENCES `courses`(`id`)
                    ON UPDATE CASCADE ON DELETE CASCADE
);
```

Reminder

Reminder
========

The reminder model represents a scheduled reminder

SQL Table
---------

**Name:** reminders

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col><col></colgroup><tbody><tr><th class="confluenceTh"><p>Field</p></th><th class="confluenceTh"><p>Type</p></th><th class="confluenceTh"><p>Null</p></th><th class="confluenceTh"><p>Key</p></th><th class="confluenceTh"><p>Default</p></th><th class="confluenceTh"><p>Description</p></th></tr><tr><td class="confluenceTd"><p>id</p></td><td class="confluenceTd"><p>varchar(36)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p>PRI</p></td><td class="confluenceTd"><p>uuid()</p></td><td class="confluenceTd"><p>Unique ID</p></td></tr><tr><td class="confluenceTd"><p>user</p></td><td class="confluenceTd"><p>varchar(36)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p>users(id); UC/DC</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>User to deliver reminder to</p></td></tr><tr><td class="confluenceTd"><p>event</p></td><td class="confluenceTd"><p>varchar(36)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p>events(id); UC/DC</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>Event reminder is for</p></td></tr></tbody></table>

**Creation Statement**  Expand source

```sql
CREATE TABLE `reminders` (
    `id`      VARCHAR(36) PRIMARY KEY DEFAULT (uuid()),
    `user`    VARCHAR(36) NOT NULL,
    `event`   VARCHAR(36) NOT NULL,

    FOREIGN KEY (`user`)
                   REFERENCES `users`(`id`)
                   ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (`event`)
                   REFERENCES `events`(`id`)
                   ON UPDATE CASCADE ON DELETE CASCADE
);
```

Todo

Todo
====

The todo model represents an entry in a user's To-Do list

SQL Table
---------

**Name:** todo

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col><col></colgroup><tbody><tr><th class="confluenceTh"><p>Field</p></th><th class="confluenceTh"><p>Type</p></th><th class="confluenceTh"><p>Null</p></th><th class="confluenceTh"><p>Key</p></th><th class="confluenceTh"><p>Default</p></th><th class="confluenceTh"><p>Description</p></th></tr><tr><td class="confluenceTd"><p>id</p></td><td class="confluenceTd"><p>varchar(36)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p>PRI</p></td><td class="confluenceTd"><p>uuid()</p></td><td class="confluenceTd"><p>Unique ID</p></td></tr><tr><td class="confluenceTd"><p>user</p></td><td class="confluenceTd"><p>varchar(36)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p>users(id); UC/DC</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>User To-Do is for</p></td></tr><tr><td class="confluenceTd"><p>name</p></td><td class="confluenceTd"><p>varchar(64)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>Name of the To-Do</p></td></tr><tr><td class="confluenceTd"><p>completed</p></td><td class="confluenceTd"><p>boolean</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>FALSE</p></td><td class="confluenceTd"><p>Flag indicating To-Do completion</p></td></tr></tbody></table>

**Creation Statement**  Expand source

```sql
CREATE TABLE `todo` (
    `id`      VARCHAR(36) PRIMARY KEY DEFAULT (uuid()),
    `user`    VARCHAR(36) NOT NULL,
    `name`    VARCHAR(64) NOT NULL,
    `completed` BOOL NOT NULL DEFAULT FALSE,

    FOREIGN KEY (`user`)
                  REFERENCES `users`(`id`)
                  ON UPDATE CASCADE ON DELETE CASCADE
);
```

Session

Session
-------

The session model connects a session tokento a user's account

**This table is not reflected in the application**

SQL Table
---------

**Name:** sessions

<table class="wrapped relative-table confluenceTable" style="width: 59.304%;"><colgroup><col style="width: 6.95594%;"><col style="width: 10.7899%;"><col style="width: 5.8738%;"><col style="width: 18.2239%;"><col style="width: 21.7011%;"><col style="width: 36.4553%;"></colgroup><tbody><tr><th class="confluenceTh"><p>Field</p></th><th class="confluenceTh"><p>Type</p></th><th class="confluenceTh"><p>Null</p></th><th class="confluenceTh"><p>Key</p></th><th class="confluenceTh"><p>Default</p></th><th class="confluenceTh"><p>Description</p></th></tr><tr><td class="confluenceTd"><p>token</p></td><td class="confluenceTd"><p>varchar(36)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p>PRI</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>Unique token to authenticate the user</p></td></tr><tr><td class="confluenceTd"><p>user</p></td><td class="confluenceTd"><p>varchar(36)</p></td><td class="confluenceTd"><p>NO</p></td><td class="confluenceTd"><p>users(id); UC/DC</p></td><td class="confluenceTd"><p><br></p></td><td class="confluenceTd"><p>The user token authenticates</p></td></tr><tr><td colspan="1" class="confluenceTd">created</td><td colspan="1" class="confluenceTd">datetime</td><td colspan="1" class="confluenceTd">NO</td><td colspan="1" class="confluenceTd"><br></td><td colspan="1" class="confluenceTd">CURRENT_TIMESTAMP</td><td colspan="1" class="confluenceTd">Date the token was created, used for expiry</td></tr></tbody></table>

  

**Creation Statement**  Expand source

```sql
CREATE TABLE `sessions` (
    `token`  VARCHAR(36) PRIMARY KEY
                COMMENT 'Unique token to authenticate the user', 
    `user`   VARCHAR(36) NOT NULL
                COMMENT 'The user token authenticates',
    `created` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP
                COMMENT 'Date the token was created, used for expiry', 

    FOREIGN KEY (`user`)
                   REFERENCES `users`(`id`)
                   ON UPDATE CASCADE ON DELETE CASCADE
);
```

Application

Application
===========

Table stored in local cache with installation-specific data.

**This table is not reflected in server****.**

SQL Table
---------

**Name:** \_application

<table class="wrapped confluenceTable"><colgroup><col><col><col><col><col><col></colgroup><tbody><tr><th class="confluenceTh"><p>Field</p></th><th class="confluenceTh"><p>Type</p></th><th class="confluenceTh"><p>Null</p></th><th class="confluenceTh"><p>Key</p></th><th class="confluenceTh"><p>Default</p></th><th class="confluenceTh"><p>Description</p></th></tr><tr><td class="confluenceTd">lastUpdate</td><td class="confluenceTd">datetime</td><td class="confluenceTd">NO</td><td class="confluenceTd"><br></td><td class="confluenceTd">CURRENT_TIMESTAMP</td><td class="confluenceTd">Date/time of last update from server</td></tr><tr><td colspan="1" class="confluenceTd">newData</td><td colspan="1" class="confluenceTd">boolean</td><td colspan="1" class="confluenceTd">NO</td><td colspan="1" class="confluenceTd"><br></td><td colspan="1" class="confluenceTd">false</td><td colspan="1" class="confluenceTd">Indicates if there is new data to be uploaded</td></tr><tr><td class="confluenceTd">localUser</td><td class="confluenceTd">varchar(36)</td><td class="confluenceTd">YES</td><td class="confluenceTd">users(id); UC/DR</td><td class="confluenceTd">NULL</td><td class="confluenceTd">UUID of the local user</td></tr><tr><td colspan="1" class="confluenceTd">token</td><td colspan="1" class="confluenceTd">varchar(36)</td><td colspan="1" class="confluenceTd">YES</td><td colspan="1" class="confluenceTd"><br></td><td colspan="1" class="confluenceTd">NULL</td><td colspan="1" class="confluenceTd">Session token used to authenticate with API</td></tr></tbody></table>

**Creation Statement**  Expand source

```sql
CREATE TABLE `_application` (
    `lastUpdate`	datetime DEFAULT CURRENT_TIMESTAMP,
    `localUser`		VARCHAR(36) NOT NULL,

    FOREIGN KEY (`localUser`)
                  REFERENCES `users`(`id`)
                  ON UPDATE CASCADE ON DELETE RESTRICT
);
```