# User
A `User` is someone who participates in Intraclub

## Fields
- `FirstName`: First name of this particular `User`
- `LastName`: Last name of this particular `User`
- `Phone number`: Phone number to contact this `User`
- `EmailAddress`: Email address to contact this `User`
  - `Unique` constraint
  - `Primary Key` for this record
  - `User`s are registered by `EmailAddress` and use an emailed one-time-use link for sign-in

## Assignment types
- User-to-role (one-to-many)
- User-to-Player (one-to-many)
- User-to-Team (one-to-one)

## Referenced by
- Comments
- Lineups
- Drafts

## Ownership
- Editable by: System Administrator, self
- Viewable by: Anyone
