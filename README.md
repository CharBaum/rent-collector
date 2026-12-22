# Rent Collector

A phone page for sending monthly rent reminders by text.

- Each house has a button that opens Messages with the reminder written, and one that copies it.
- `reminder.ics` is a calendar event for the 3rd of every month at 9 AM, starting January 3, 2027.
- Full addresses and phone numbers are never in this repository. They are entered in the app and
  kept on the device and in the setup link (after the `#`, which browsers do not send to the site).
- `form.html` asks for the setup details and puts the answers in a text message, with a link that opens the app filled in.
- `reminders/` has the same calendar event as `reminder.ics` for every other day from the 1st to the 28th.
