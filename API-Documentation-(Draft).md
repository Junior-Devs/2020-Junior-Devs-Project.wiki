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


#### Other

```/ep/user/``` - returns {username, bio, country, avatar, joined} from **Table: fact_users**

```/ep/course/``` - returns {name, description} from **Table: dim_courses**

```/ep/user_courses/``` - returns {course_id, user_progress, sections_complete, quiz_score} from **Table: dim_user_courses**





## Table Schema

#### Table: fact_users

Table containing information about every user.

**username** : _varchar[]_ - Username selected by user (Unique).

**bio_desc**: _varchar[] - A short bio description of user.

**country_code**: _varchar[]_ - Country code for country where user resides.

**avatar**: _varchar[]_ - Link to user avatar picture.

**admin**: _boolean_ - Boolean value to indicate if user is an administrator.

**joined**: _timestamp_ - Timestamp value indicating when the user signed up.



#### Table: dim_user_courses

Table containing information about the courses that users are participants of.

**userid**: _numeric_ - id from **Table: fact_users** relating user to courses.

**courseid**: _numeric_ - id from **Table: dim_courses** relating course details to user.

**user_progress**: _float_ - indicating user progress in **course_id** course.

**sections_complete**: _varchar[]_ - a list of sections completed by the user.

**quiz_score**: varchar[] - a list of the highest scores a user obtained for quizzes (comma separated).



#### Table: dim_courses

Table containing information about each individual course.

**name**: _varchar[]_ - Text name of course.

**description**: _varchar[]_ - Description of the course.



#### Table: dim_country

Table containing text values of countries users reside in.

**country_code**: _numeric_ - 2 digit code as used in **Table: country_code**.

**short_desc**: _varchar_ - Abbreviated country name.

**long_desc**: _varchar[]_ - Full Country name.



#### Table: user_cred

Table containing credentials of user.

**username**:_varchar[]_ - Login Username.

**password**:_varchar[] - hashed user password.

**locked**: _boolean_ - Indicating if the user account is locked and needs recovery.

**attempts**: _numeric_ - Consecutive failed login attempts.