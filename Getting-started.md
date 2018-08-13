This is an Spring Boot application with an H2 inmemory embedded database.

You can import this project on your eclipse as an "Existing maven project" 

to run it, run SocialmediaApplication.java as a Java Application
this will expose the API under http://localhost:8080

If you want to test the API, these are some rest call examples

`// CREATING POSTS WITH USERS`
`POST: http://localhost:8080/social/posts`

`BODY application/json:`
`{`
  `"text": "Hello World",`
  `"user": {`
        `"userName": "sandroalm"`
    `}`
`}`

`BODY application/json:`
`{`
  `"text": "This is my first Post",`
  `"user": {`
        `"userName": "obama"`
    `}`
`}`

`BODY application/json:`
`{`
  `"text": "Hey there, check out my second post",`
  `"user": {`
        `"userName": "obama"`
    `}`
`}`

`BODY application/json:`
`{`
  `"text": "i'm awesome!",`
  `"user": {`
        `"userName": "veryFamousOne"`
    `}`
`}`


`to follow these guys:`
`POST http://localhost:8080/social/users/follow/obama`
`BODY application/json:`
`{`
    `"userName": "sandroalm"`
`}`

`POST http://localhost:8080/social/users/follow/veryFamousOne`
`BODY application/json:`
`{`
    `"userName": "sandroalm"`
`}`

`want to check the timeline ?`
`POST http://localhost:8080/social/users/timeline`
`BODY application/json:`
`{`
    `"id": 3,`
    `"userName": "sandroalm"`
`}`