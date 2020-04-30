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

#### Other

```/ep/user/``` - returns {username, bio, country, avatar, joined} from **Table: fact_users**

```/ep/course/``` - returns {name, description} from **Table: dim_courses**

```/ep/user_courses/``` - returns {course_id, user_progress, sections_complete, quiz_score} from **Table: dim_user_courses**
