
A `User` is someone who participates in Intraclub

## Fields
```go
type User struct {
   ID        RecordId    // unique ID for this User
   FirstName string      // first name of this particular User
   LastName  string      // last name of this particular User
   Phone     PhoneNumber // PhoneNumber to contact this particular User
   Email     Email       // EmailAddress to contact this particular User
}
```
## Field constraints
- `Email` must be unique in the system

## Field notes
- `User`s are registered by `EmailAddress` and use an emailed one-time-use link for sign-i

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
