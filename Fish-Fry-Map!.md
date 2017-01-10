# Things we want to capture

(This is a pseudo data model).

| field | type | what is this | critical | 
| --- | --- | --- | --- | 
| venue name | string | name of the the place | yes |
| venue desc | string | any instructions about the venue (e.g., entrance is on the side) | no |
| venue address | string | number street, city, state zip (e.g., 345 Main St., Anytown, PA 15001 | yes | 
| open Ash Wednesday | boolean | indicate if open on Ash Wednesday | no | 
| open Friday | boolean | indicate if open on Good Friday | no | 
| church | boolean | indicate if venue is a church | no | 
| takeout | boolean | indicate if take-out is available | no | 
| alcohol | boolean | indicate if alcohol is served | no | 
| homemade pierogies | boolean | indicate if piergies are homemade (if no piergies, leave empty) | no |
| lunch | boolean | indicate if lunch is served | no | 
| datetime | TBD | array of datetime ranges, each item representing an event | yes |
| menu | string | text dump of menu items and prices if available | no |
| etc | string | describe any other things (e.g., Delivery for local businesses only; minimum $50 order) | no |
| phone | int | phone number | no |
| email | string | email | no |
| website | url | event url if available, venue url otherwise | no |
| publish | boolean | flag to indicate if row is to be published, if it has been verified | yes | 

Null values are OK! Leave it blank if not known.

# Dates/times

Need to represent multiple dates, with potentially multiple time ranges for each date (e.g., lunch 11:30-1, dinner 4-7)