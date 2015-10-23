# Theoretical design of the user table

## User table

User table shall have following fields:
* user id: An integer. Distinct for all entries.
* email: Email address. (A string that matches this regular expression: `^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$`) Distinct for all entries.
* hashed password: A string representation of the hash value of the user's password.
* given name: Given name of the user. (string)
* surname: Surname of the user. (string)

I omitted a possible username field on purpose. I find logging in with email address much more convenient than logging in with a username. Other than logging in we can display user's full name wherever identification is necessary.

## User specialty table

A user may have several specialties. So we will have a separate table for those.

User specialty table shall have following fields:
* user id: Foreign key from user table.
* specialty: A string describing one of user's specialties.

## User interest table

A user may have several interests. So we will have a separate table for those.

User interest table shall have following fields:
* user id: Foreign key from user table.
* interest: A string describing one of user's interests.

## Example

At that point, I find providing an example beneficial. Here a hypothetical state of those three tables in a 2 user environment:

| user id | email | hashed password | given name | surname |
| ------- | ----- | --------------- | ---------- | ------- |
| 1 | llehrman@example.com | 263b4 | Leisha | Lehrman |
| 2 | rrexford@example.com | 61eb0 | Roberto | Rexford |
 