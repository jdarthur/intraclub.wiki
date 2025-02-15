
A `User` is someone who participates in Intraclub

## Fields
- `FirstName string`: First name of this particular `User`
- `LastName string`: Last name of this particular `User`
- `Phone number PhoneNumber`: Phone number to contact this `User`
- `EmailAddress EmailAddress`: Email address to contact this `User`
  - `Unique` constraint
  - `Primary Key` for this record
  - `User`s are registered by `EmailAddress` and use an emailed one-time-use link for sign-in

## Assignment types
- `User`-to-`Role` (one-to-many)
- `User`-to-`Player` (one-to-many)
- `User`-to-`Team` (one-to-one)

## Referenced by
- `Comment`s
- `Lineup`s
- `Draft`s

## Ownership
- Editable by: `SystemAdministrator` roles in the system, `self`
- Viewable by: _Anyone_
