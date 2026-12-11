# Accepted recipients

*New in 2.1.0.* Limits which recipient addresses the receiver accepts, so mail sent to it by mistake is refused instead of landing in the channel. Leave it empty to accept every recipient (the behaviour before 2.1.0).

## Syntax

One entry per line:

```
# Lab results
intake@example.org
results@example.org

# Everything for the scanner domain
@scan.example.org
```

- `name@domain` accepts that address.
- `@domain` accepts every address in that domain, **not** its subdomains: `@example.org` does not accept `a@lab.example.org`.
- Matching ignores case: `Intake@Example.ORG` matches `intake@example.org`.
- `#` starts a comment; empty lines are ignored.
- Any other line (spaces inside, angle brackets, no `@`, nothing after `@`, two `@`) stops the channel from deploying with a message that names the line.

## What the sender sees

| Situation | Reply |
|---|---|
| `RCPT TO` for an address on the list | `250` as usual |
| `RCPT TO` for an address not on the list | `550 5.1.1 Recipient not accepted here`. The other recipients of the same mail are still accepted |
| `DATA` after every recipient was refused | `554 5.5.1 No valid recipients`. Nothing reaches the channel |

So a mail to `intake@example.org` and `wrong@example.org` reaches the channel with only `intake@example.org` in `rcptTo`, and the sender gets a bounce for the other address.

## Tips

- To also accept subdomains, list each one: `@lab.example.org`, `@scan.example.org`.
- Senders cannot be filtered here; use a filter in the channel on `mailFrom`.
- Client IP addresses cannot be filtered here; use *Local Address* and a firewall.
