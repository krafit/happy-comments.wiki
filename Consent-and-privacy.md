## What is stored

One row per subscription, in the plugin's own table:

| | |
|---|---|
| Email address | needed to send anything |
| Post, and comment for replies-only | what they subscribed to |
| Status | pending, confirmed or unsubscribed |
| Signed up at, confirmed at | both in GMT |
| Signup network, confirm network | truncated IP addresses, see below |
| Source | comment form or standalone form |
| Consent wording version | which sentence they agreed to |
| Confirmed by | the subscriber, or an admin who set it by hand |

Nothing is kept anywhere else. No separate log.

## IP addresses are truncated

Full addresses are never stored. IPv4 loses its last octet, IPv6 is masked to a /64:

```
198.51.100.237                    →  198.51.100.0
2001:db8:85a3:1234:5678:8a2e:…    →  2001:db8:85a3:1234::
```

This uses WordPress's own `wp_privacy_anonymize_ip()`, the same function core uses for comment IPs.

The reasoning: a /24 still evidences the network the consent came from, which is all the record needs to support. The last octet only narrows it to a household, and that is exactly the part data minimisation says to drop.

Store full addresses with `happy_comments_consent_ip` if you have a reason to — the filter gets both the truncated and the full value. Return an empty string to store none at all.

## The wording version is the useful part

Knowing somebody ticked a box in 2026 proves very little. Knowing they agreed to wording version 3, and still having version 3 on file, proves something.

Every time the consent sentence changes, the version increments and the old wording is archived along with the privacy link it pointed at. A subscription's detail view shows the exact sentence that person was shown, not the current one — and says so plainly when a version is on record but its wording has been lost.

## Confirmed by hand is marked as such

You can mark a subscription confirmed from the admin, which is genuinely needed sometimes: somebody replies to the confirmation mail instead of clicking it, or asks to be added in person.

That is not a double opt-in and the record says so. The confirming user is stored, no IP is recorded, and the detail view distinguishes *"the subscriber, by email link"* from *"set by hand in the admin by …"*.

## WordPress privacy tools

Both are registered, so subscriptions are covered by the normal data request flow under **Tools → Export/Erase Personal Data**:

- **Export** returns every subscription for an address, with the full consent record
- **Erase** deletes the rows outright

Erasure deletes rather than anonymises. The address is the only thing a subscription identifies and the only thing it is for; an anonymised row would not be a record of anything.

A suggested paragraph is added to the privacy policy draft under **Settings → Privacy**. Read it before publishing — it describes what this plugin does, not what your site does overall.

## Retention

Unconfirmed subscriptions are deleted after two days by default. Confirmed and unsubscribed rows are kept until the post is deleted, the subscriber unsubscribes and is removed, or the plugin is deleted.

Deleting a post deletes its subscriptions. Trashing one does not, because trashing is reversible.

## Uninstall

Deleting the plugin removes the table, every option, the scheduled events, the screen-option user meta and the throttle transients. Deactivating alone changes nothing.
