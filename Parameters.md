The site uses the following URL scheme

```
/division/<division name>/<view?>/<season name?>

Or 

/score/<id>

Or

/tournament/<id>
```
Both `view` and `season name` are optional.

Parameters for the URLs above are divided into 2 sections, global parameters and fixture filters

## global parameters
These parameters work for any address:

### `?embed=true`
Return a version of the site that:
- has the header, menu and footer removed
- opens all links in a new window

### `?controls=false`
Hide the division controls and filters from the page


## fixture specific parameters
### `?date=<date>`
Only show fixtures for the given `<date>`. `<date>` can be a month or a day for example
- `?date=2023-07` - any fixture in july
- `?date=2023-07-03` - any fixture on 3rd july

`<date>` can be repeated, separated with a comma, for example

```
?date=2023-07,2023-07
```

`<date>` can also be any of the following values:
- past
- future
- prev-and-next

Would return any fixtures from July or August 2023

### `?type=<note>`
Type can be any one of the following values:
- league
- qualifier
- tournament

### `?note=<type>`
Only show dates, and their fixtures, where a note is present and starts with `<note>`

If `<note>` is `only-with-fixtures` then the date will be hidden if there are no fixtures that match the other filters.

### `?team=<team>`

### `#show-who-is-playing`

### `not(...)`