# Waiting-list clean-up: unconfirmed registrations (every 30 days)

Policy: registrations not confirmed within 30 days are deleted.

Kit free plan has no automatic delete, so this is a monthly manual routine (about 2 minutes).

1. Kit → Subscribers → filter **Status = Unconfirmed**.
2. Add filter **Subscribed to form = The App – Waiting List**.
3. Add filter **Subscribed before = (today minus 30 days)**.
4. Check the list: only people who never clicked "Confirm my email address".
5. Select all → **Delete** (or Bulk actions → Delete). Confirm.
6. Do NOT touch Confirmed/Active subscribers, the free-guide form, or any other segment.
7. Note the date and count in a log line below.

Log: YYYY-MM-DD, N deleted

Notes
- Kit only counts a contact as "Unconfirmed" until the confirmation link is clicked.
- Unsubscribed waiting-list contacts: marketing stops at once; remove unneeded data within 30 days (Subscribers → Unsubscribed → delete), keeping nothing beyond minimal suppression/consent records.
- Optional: a recurring monthly reminder can be scheduled for you.
