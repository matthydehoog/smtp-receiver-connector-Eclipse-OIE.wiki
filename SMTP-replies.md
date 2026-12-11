# SMTP replies

The answer to the sender follows the channel: `250` only after the channel has accepted the mail.

| Reply | When |
|---|---|
| `250 2.0.0 Ok: queued as <id>` | The channel accepted the message (`<id>` is the engine's message id) |
| `451 4.3.0` | Channel stopped, could not store the message, or the message ended with status ERROR. The sender retries later |
| `530` / `535` / `538` | Login required / wrong credentials / login only over TLS. Three wrong logins close the connection |
| `552` | Larger than *Max message size* |
| `452` | More than *Max recipients* |
| `550 5.1.1` | `RCPT TO` for an address not on [[Accepted recipients]] (2.1.0+) |
| `554 5.5.1` | `DATA` when every recipient was refused (2.1.0+) |
| `421` | Too many connections, idle too long, or the channel is stopping |
| `503`, `501`, `500` | Wrong order, wrong syntax, unknown command |

**At-least-once delivery.** A `451` for a message that ended with status ERROR means the message *is* in the channel and the sender will deliver it again. A mail can arrive twice, never zero times. Filter on `Message-ID` if duplicates matter.

When a channel stops or redeploys, idle clients get `421` at once; a mail being processed is finished first (up to 5 seconds).

Not supported: `DSN`, `CHUNKING`/`BDAT`, `AUTH CRAM-MD5`/`XOAUTH2`, greylisting, rate limiting, spam filtering.
