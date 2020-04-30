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
