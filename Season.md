a `Season` is an individual league season commissioned by a `Commissioner` (or co-commissioners)

## Fields
```go
type Season struct {
   ID            RecordId   // unique ID for this Season
   Name          string     // name of the Season, e.g. _Men's Intraclub 2025_
   Commissioners []RecordId // IDs of the User(s) who commission this league for this Season
   Teams         []RecordId // IDs of the Team participating in this Season
   Weeks         []RecordId // IDs of each Week of this Season[
   Draft         RecordId   // Draft results for this Season
}
```

## Field constraints
 - `Season` record is created after a `Draft` has completed
 - `Teams` may not be changed after creation
 - `Draft` ID may not be changed after creation
 - `Weeks` may be edited only after season-start via `Season.RainDelay()`

## Referenced by
- `Blurb`-to-`Season` (one-to-one)
- `Team`-to-`Season` (one-to-one)
- `Week`-to-`Season` (many-to-one)
- `Draft`-to-`Season` (one-to-one)

## Ownership
- Editable by: `User` IDs who are in the `Commissioner` list for the `Season`
- Viewable by: _Anyone_