* The app can be run with standard: mvn spring-boot:run

* Spring profile "bootstrap" will load some data

* Can be run by script run_w_bootstrap.sh or run_w_bootstrap.bat (requires mvn registed in PATH env variable)

* To run jacoco test coverage report (.bat only) : jacoco_report.bat (requires mvn registed in PATH env variable)

* I'm trying to maintain some velocity while working on the app, but I've got to take breaks for my real job.
However I'm tracking the time when I work on the implementation using Issue tracking.
From time of creation to the time of completion of given issue represents roughly, how long it took me to make
a feature working.

* Using H2 for now, but might migrate soon to something better. At least I'll attempt to make it file based, not in-mem,
so that I can test how does the app hold up over time

* Employee resource will be accessible under:
  - GET uma/employee - list all

  - GET uma/employee?name=x,y&surname=b,c 
    
    -- search for Employee where (name=x or name=y) and (surname=b or surname=c) etc.
    -- I thought about just using Elasticsearch for this, but I understand the task is to
    -- implement something from scratch, so I went with a query builder implementation

  - GET uma/employee/123 - list 123 id

  - DELETE uma/employee/123 - delete 123 id

  - PUT uma/employee/123 - update 123 id

  - POST uma/employee - create
  
So it's not a very mature API considering the REST maturity model guidelines. And PUT will not create new resources on empty ID, I'm limitting creation to POST. I'm also ignoring other HTTP verbs like OPTIONS, TRACE etc., since it's not crucial and time is limited.

Example JSON payload for PUT and POST:

{
    "id": 3,
    "grade": 10,
    "salary": 0,
    "name": "Walter",
    "surname": "White"
}

* For PUT/POST only content-type "application/json" supported (no plaintext)

* H2 console is available under localhost:8000/uma/h2 (reference application.properties)

* Added jacoco for test coverage