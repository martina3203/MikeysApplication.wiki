# Database Design

The application makes use of SQLite when it generates a database file. The Database object is RunnerDatabase and is contained in the RunnerDatabase.h and RunnerDatabase.cpp files. Below is the database entries, attributes, and their corresponding datatypes.   

As of this current release, there are three tables maintained in the database: An Athlete table, an Event table, and a Profile Table. The Athlete Table contains a listing of all of the athletes in the database. The Event table contains all of the events, times, and corresponding athletes. Finally, the Profile Table contains the profiles that contain all of the corresponding athletes relating to some type of grouping (Sprinters, Long Distance, etc.).

## Athlete Table
* **ID_NUMBER; integer, KEY VALUE AUTOINCREMENT**
* NAME_COLUMN; varchar(80)

## Event Table
* **ID_NUMBER; integer, KEY VALUE AUTOINCREMENT**
* NAME_COLUMN; varchar(80)
* RUNNER_COLUMN; integer, corresponds to Athlete ID Number
* EVENT_TIME_COLUMN; varchar(30)
* EVENT_DATE_COLUMN; varchar(25)
* EVENT_ORDER_COLUMN; integer

## Profile Table
* **ID_COLUMN; integer, KEY VALUE AUTOINCREMENT**
* NAME_COLUMN; varchar(80)
* ATHLETE_LIST_COLUMN; TEXT