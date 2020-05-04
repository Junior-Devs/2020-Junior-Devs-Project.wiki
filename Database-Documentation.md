# Database Documentation

## General

- PostgreSQL is used as DBMS.

## Database Schema

#### fact_course_content
Table to store course content

```course_id``` : _int_ - Numeric value of course

```module_id``` : _int_ - Numeric value of module

```card_id``` : _int_ - Numeric value of card

```card_content``` : _varchar_ - Text content of card

```media_link``` : _varchar[40]_ - Link to media of card

```approved``` : _boolean_ - Content approved for use

**Note:** ```course_id```, ```module_id``` and ```card_id``` together form the unique index for the content.


#### fact_users
Table to store user information

```username``` : _varchar[30]_ - Username of User

```bio_desc``` : _varchar_ - Bio Description of the user

```country_code``` : _int_ - Numeric code representing country

```avatar``` : _varchar[40]_ - Text link pointing to avatar image uploaded

```admin``` : _Boolean_ - Indicated if the user is an admin or not

```joined``` : _timestamp_ - Date user joined
