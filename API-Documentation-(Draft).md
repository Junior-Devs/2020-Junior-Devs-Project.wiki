# API Documentation

## General

- PostgreSQL is used as DBMS.
- All endpoints will return true JSON Objects.
- All returned JSON Objects will include a ```"result"``` key with a value of ```200``` for successful data retrieval and ```400``` if unsuccessful.

## Endpoints

#### add_content

To add course content:

```/ep/add_content/```

Takes arguments:

```?course='value'&module='value'&card='value'&content='value'&media='value'```

All arguments are required.

Returns:

```{"result" : 200}``` if successful

```{"result" : 400}``` if not successful

#### get_content

To retrieve course content:

```/ep/get_content/```

Takes arguments:

```?course='value'&module='value'&card='value'```

All arguments are required.

Returns:

```{"result" : 200, "content": "card text content", media : "link to media if relevant otherwise empty"}``` if successful

```{"result" : 400}``` if not successful

#### get_userdata

To retrieve user data:

```/ep/get_userdata/```

Takes arguments:

```?username='value'&country='value'```

```country``` should either be ```long``` or ```short``` to indicate which format should be returned. If ```country is omitted, ```short``` will be the default.

Username argument is required.

Returns:

```{"result" : 200, bio: "A text bio of the user", country: "Great Britain" or "GB", avatar: "https://link.to/avatar/image" , admin: "True", joined: "YY-MM-DD" }``` if successful

```admin``` will not be present if the user is not an admin.

```{"result" : 400}``` if not successful


#### get_usercourses

To retrieve user course data:

```/ep/get_usercourses/```

Takes arguments:

```?username='value'```

All arguments are required.

Returns:

```{"result" : 200, "_course_id" : {coursename: "A Text Name of the course", progress: "20", mod_cards_complete: "00:00, 00:00, 00:00" , quizscores: "80, 95, 100"}, "_course_id" : {coursename: "A Text Name of the course", progress: "80", mod_cards_complete: "00:00, 00:00" , quizscores: "85, 75"} } ``` if successful

```{"result" : 400}``` if not successful



#### Other

```/ep/course/``` - returns {name, description} from **Table: dim_courses**
