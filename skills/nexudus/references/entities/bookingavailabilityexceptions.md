# BookingAvailabilityExceptions

<!-- BEGIN:GENERATED entity=BookingAvailabilityExceptions -->

A BookingAvailabilityException, called a booking closure in the dashboard (Settings > Bookings > Booking closures), stops bookings of resources between FromTime and ToTime (UTC). It blocks the Resources listed, or every resource at the location and at its child locations when Resources is empty. Anyone who tries to book a blocked resource in that period is refused with the exception's Message. EveryYear repeats it on the same dates every year (e.g. public holidays); Active = false keeps the record but blocks nothing. Use it for holidays, closures and maintenance work.

BookingAvailabilityExceptions support Search, Get, Create, Update, Delete.
BookingAvailabilityExceptions also support entity commands.

| Command | Description |
| --- | --- |
| `nexudus bookingavailabilityexceptions list --agent` | List all bookingavailabilityexceptions |
| `nexudus bookingavailabilityexceptions list --id <id> --agent` | Filter by single ID |
| `nexudus bookingavailabilityexceptions list --id <id1> --id <id2> --agent` | Filter by multiple IDs |
| `nexudus bookingavailabilityexceptions list --unique-id <guid> --agent` | Filter by UniqueId (GUID) |
| `nexudus bookingavailabilityexceptions list --business-name <value> --from-time <value> --agent` | Filter bookingavailabilityexceptions by properties |
| `nexudus bookingavailabilityexceptions list --page-number 2 --page-size 10 --agent` | Paginated list |
| `nexudus bookingavailabilityexceptions list --order-by <property> --dir 0 --agent` | Sort results (0=asc, 1=desc) |
| `nexudus bookingavailabilityexceptions get <id> --agent` | Get single bookingavailabilityexception |
| `nexudus bookingavailabilityexceptions create --business-id <value> --from-time <value> --to-time <value> --message <value> --agent` | Create bookingavailabilityexception |
| `nexudus bookingavailabilityexceptions update <id> --name "New Name" --agent` | Update bookingavailabilityexception |
| `nexudus bookingavailabilityexceptions delete <id> --yes --agent` | Delete bookingavailabilityexception (no prompt) |
| `nexudus bookingavailabilityexceptions run-command <key> <ids> --agent` | Run entity command |

#### BookingAvailabilityException list filter options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the business linked to this record |
| `--business-name` | string | Display value for Business.Name. |
| `--from-time` | DateTime | Start of the blocked period, in UTC. With EveryYear, the same date and time is blocked every year. |
| `--from-from-time` | range | |
| `--to-from-time` | range | |
| `--to-time` | DateTime | End of the blocked period, in UTC. Must be later than FromTime. |
| `--from-to-time` | range | |
| `--to-to-time` | range | |
| `--message` | string | Message shown to customers who try to book a blocked resource during this period, e.g. 'We are closed for the holidays and reopen on 2 January.' |
| `--active` | bool | Whether this exception blocks bookings. An inactive exception is kept but blocks nothing. |
| `--every-year` | bool | Repeats the exception every year on the same dates (e.g. public holidays). Set it explicitly: false for a one-off closure. |
| `--from-created-on` | range | |
| `--to-created-on` | range | |
| `--from-updated-on` | range | |
| `--to-updated-on` | range | |

#### BookingAvailabilityException sorting

| Option | Description |
| --- | --- |
| `--order-by <property>` | Property name to sort by |
| `--dir <0\|1>` | Sort direction: 0 = ascending, 1 = descending |

Default sort: `Id` ascending. If no `--order-by` is specified, the API returns results ordered by `Id` (ascending).

#### BookingAvailabilityException create options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long, required | ID of the business linked to this record |
| `--resources` | list, repeat flag | Resources this exception blocks. Leave empty to block every resource at the location and at its child locations. |
| `--added-resources` | list, repeat flag | IDs added to the Resources relationship. |
| `--removed-resources` | list, repeat flag | IDs removed from the Resources relationship. |
| `--from-time` | DateTime, required | Start of the blocked period, in UTC. With EveryYear, the same date and time is blocked every year. |
| `--to-time` | DateTime, required | End of the blocked period, in UTC. Must be later than FromTime. |
| `--message` | string, required | Message shown to customers who try to book a blocked resource during this period, e.g. 'We are closed for the holidays and reopen on 2 January.' |
| `--active` | bool | Whether this exception blocks bookings. An inactive exception is kept but blocks nothing. |
| `--every-year` | bool | Repeats the exception every year on the same dates (e.g. public holidays). Set it explicitly: false for a one-off closure. |

#### BookingAvailabilityException update options

| Option | Type | Description |
| --- | --- | --- |
| `--business-id` | long | ID of the business linked to this record |
| `--resources` | list, repeat flag | Resources this exception blocks. Leave empty to block every resource at the location and at its child locations. |
| `--added-resources` | list, repeat flag | IDs added to the Resources relationship. |
| `--removed-resources` | list, repeat flag | IDs removed from the Resources relationship. |
| `--from-time` | DateTime | Start of the blocked period, in UTC. With EveryYear, the same date and time is blocked every year. |
| `--to-time` | DateTime | End of the blocked period, in UTC. Must be later than FromTime. |
| `--message` | string | Message shown to customers who try to book a blocked resource during this period, e.g. 'We are closed for the holidays and reopen on 2 January.' |
| `--active` | bool | Whether this exception blocks bookings. An inactive exception is kept but blocks nothing. |
| `--every-year` | bool | Repeats the exception every year on the same dates (e.g. public holidays). Set it explicitly: false for a one-off closure. |

### BookingAvailabilityException (key fields)

`Id`, `BusinessName`, `FromTime`, `ToTime`, `Message`, `Active`

**List properties (only returned by `get`, not by `list`):** `Resources`, `AddedResources`, `RemovedResources`

<!-- END:GENERATED entity=BookingAvailabilityExceptions -->
