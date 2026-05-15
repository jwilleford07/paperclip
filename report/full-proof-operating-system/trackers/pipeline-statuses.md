# Booking Pipeline Statuses

Use these exact statuses in the `Status` column of `leads.csv`.

## Active Statuses

- `New inquiry`: A person has reached out, but no response has been sent yet.
- `Needs details`: You need date, location, guest count, event type, service hours, or bar expectations.
- `Qualified`: The event fits Full Proof and has enough detail to quote.
- `Quote sent`: A price and scope have been sent.
- `Follow-up 1`: First follow-up sent after quote.
- `Follow-up 2`: Second follow-up sent after quote.
- `Deposit requested`: Client has indicated interest and needs to pay to lock the date.
- `Booked`: Deposit is paid or booking is otherwise confirmed.
- `Event prep`: Event is booked and needs menu, shopping list, timeline, staffing, or setup details.
- `Event complete`: Service is complete and post-event follow-up is due.
- `Review requested`: Thank-you/review request has been sent.
- `Lost / archived`: Lead is not active.

## Pipeline Rule

No active lead should sit without a `Next Action` and `Next Follow-Up Date`.
