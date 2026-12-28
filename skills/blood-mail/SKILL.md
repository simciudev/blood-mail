---
name: blood-mail
description: Send email from Blood code with the blood-mail library (packages `mail`, `mail.html`, `mail.api`, `mail.smtp`). Use when a Blood project needs to send, test, template or debug email, through SMTP, Resend, Postmark, SendGrid, Amazon SES, Brevo, MailerSend, Mailjet, MailPace, Mailtrap, SMTP2GO or ZeptoMail.
---

# blood-mail

One `mail.Message`, one `mail.Mailer` service, and layers that do the sending. The snippets match `v0.3.0` and Blood 0.0.25.

## Rules

1. Code that sends takes `needs { mail.Mailer }`. Choose the provider once, in `main`.
2. Never send again after `Unknown`. The message may already be on its way. `Retry` and `Backup` respect this, so use them and not your own loop.
3. Read keys and passwords from the environment. Never write them in code, logs or tests.
4. Do not send real mail to try something out unless the user asked. Test with `mail.Mailer.Memory`.
5. Text from users goes in blocks or `{{field}}`, which escape it. Never put it in `mail.html.raw` or `{{{field}}}`.
6. `Error` details can quote email addresses. Treat them as private in logs.

## Install

Take only what the project sends with. Then run `blood pkg lock`.

**HTTPS providers** (`mail.api`):

```blood
Package {
    name: "app"
    entry: "app.main"
    caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio]
    deps: [
        Dep { name: "mail", source: .Git { url: "https://github.com/simciudev/blood-mail.git", tag: "v0.3.0", path: "mail" }, caps: [.Clock] }
        Dep { name: "mail.html", source: .Git { url: "https://github.com/simciudev/blood-mail.git", tag: "v0.3.0", path: "mail/html" }, caps: [.Clock] }
        Dep { name: "mail.api", source: .Git { url: "https://github.com/simciudev/blood-mail.git", tag: "v0.3.0", path: "mail/api" }, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    ]
    grants: [
        Grant { via: ["http", "schedule"], caps: [.Clock] }
        Grant { via: ["http", "tls"], caps: [.Fs] }
        Grant { via: ["http", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```

**SMTP** (`mail.smtp`): keep `mail` and `mail.html`, and replace the rest:

```blood
        Dep { name: "mail.smtp", source: .Git { url: "https://github.com/simciudev/blood-mail.git", tag: "v0.3.0", path: "mail/smtp" }, caps: [.Clock, .Fs, .Net, .Random] }
    ]
    grants: [
        Grant { via: ["mail.smtp", "tls"], caps: [.Fs] }
        Grant { via: ["mail.smtp", "tls.io"], caps: [.Fs, .Net] }
    ]
```

**Both**: use the `package.blood` in the [README](https://github.com/simciudev/blood-mail#other-setups). Blood takes one grant per target, so `tls` and `tls.io` are granted once, through `mail.smtp`.

## Write a message

```blood
pub fn send_welcome(name: str, to: str, url: str) -> mail.Receipt needs { mail.Mailer } fails { mail.Error } {
    let body = mail.html.page([
        mail.html.heading("Welcome, $name"),
        mail.html.text("Your account is ready."),
        mail.html.button("Confirm address", url),
        mail.html.note("If you did not sign up, you can ignore this message."),
    ], preview: "Confirm your address")?
    let message = mail.Message.new("Acme <hi@acme.com>", to, "Welcome")
        .with_body(body)
        .add_reply_to("help@acme.com")
    mail.Mailer.send(message)?
}
```

- Blocks: `heading`, `text`, `note`, `button(label, url)`, `link(label, url)`, `image(src, alt, width)`, `list(items)`, `code` (large, for one-time codes), `divider`, `raw(html)`, `embed(body)`.
- `page` also makes the plain text. Links must be whole: `https:`, `http:`, `mailto:` or `tel:`. Pictures: `https:`, `http:` or `cid:`.
- Colors, font and width: `page([...], theme: mail.html.Theme { button: "#b00d1a" })`. Set the `dark_` colors too.
- More on a message: `add_to`, `add_cc`, `add_bcc`, `attach(mail.Attachment.new(name, content_type, bytes))`, `with_text`, `with_html`, `with_header`, `with_tag`, `with_send_at`, `with_idempotency_key`.
- A picture inside the message: attach `mail.Attachment.inline("logo", "logo.png", "image/png", bytes)` and show it with `mail.html.image("cid:logo", "Acme", 120)`.

Your own HTML with fields:

```blood
pub fn invoice(number: str) -> mail.Body fails { mail.Error } {
    let t = mail.html.Template.parse("<h1>Invoice {{number}}</h1>")?
    t.fill([("number", number.clone())])?
}
```

A missing or unknown field fails, and so does a field where it cannot be made safe, such as in `<script>`, `<style>` or an event handler. Parse once and `fill` for each message. `t.fields()` lists the names.

## Choose who sends

HTTPS, with a retry:

```blood
pub fn main() fails { mail.Error, NotFound } {
    provide { std.sys.Host } {
        let key = std.os.env("RESEND_API_KEY")?
        provide {
            std.tasks.PoolTasks,
            http.DnsLookup,
            http.Client.Live,
            mail.api.Api(mail.api.resend(key)),
            mail.Mailer.Retry(mail.RetryPolicy {}),
        } {
            let _ = send_welcome("Ana", "ana@example.com", "https://acme.com/confirm")?
        }
    }
}
```

SMTP:

```blood
pub fn main() fails { mail.Error, NotFound } {
    provide { std.sys.Host } {
        let config = mail.smtp.server("smtp.example.com")
            .with_login(std.os.env("SMTP_USER")?, std.os.env("SMTP_PASSWORD")?)
        provide { mail.smtp.Smtp(config) } {
            let _ = send_welcome("Ana", "ana@example.com", "https://acme.com/confirm")?
        }
    }
}
```

- `azure(resource, token)`, `cloudflare(account_id, token)`, `gmail(token)` and `graph(token)` need `v0.2.0` or newer. Pass current access tokens, never passwords.
- Providers in `mail.api`: `brevo(key)`, `mailersend(token)`, `mailjet(key, secret)`, `mailpace(token)`, `mailtrap(token)`, `postmark(token)`, `resend(key)`, `sendgrid(key)`, `ses(region, access_key_id, secret)`, `smtp2go(key)`, `zeptomail(token)`. Another region: `.with_base_url(url)`.
- `http.Client.Live` reuses connections, and so does `Smtp`. Keep one `provide` around all sends, and do not use `http.ClientFetch`, which connects again for every message.
- `send` blocks until the provider answers, up to 30 seconds per try. Shorten it with `.with_timeout_ms(ms)`, and all tries together with `mail.RetryPolicy { total_ms: 20_000 }`.
- `graph` refuses Bcc.
- SMTP: port 465 with TLS unless you add `.with_starttls()` (587), `.with_port(n)`, `.with_ca_pem(pem)` or `.with_plain(port)` (this machine only). `.check_login()` tests the settings without sending.
- A second provider: put `mail.api.Backup(provider)` or `mail.smtp.Backup(config)` after the first mailer.
- Staging: put `mail.Mailer.Redirect("team@acme.com")` last, and everything goes to that inbox.

## Errors

| Error | Was it sent? | What to do |
|---|---|---|
| `Invalid { field, reason }` | no | Fix the message, or choose a provider that supports the field. On `to`, the provider may block the recipient: do not try another one |
| `Rejected { status, detail }` | no | Fix the key, the sender's domain or the recipient |
| `Unavailable { detail, retry_after_ms }` | no | Try later, or use `Retry` or `Backup` |
| `Unknown { detail }` | maybe | Do not resend. Check the provider's dashboard |

A `Receipt { provider, id }` means the provider accepted the message, not that it arrived.

## Test

```blood
test "sends a welcome" {
    provide { mail.Mailer.Memory } {
        let _ = send_welcome("Ana & Bo", "ana@example.com", "https://acme.com/confirm")?
        let sent = mail.Outbox.sent()
        assert sent.len() == 1
        assert sent[0].subject == "Welcome"
        assert sent[0].html.contains("Ana &amp; Bo")
    }
}
```

`mail.Mailer.Failing(error)` fails every send, to test what the code does then. `Memory` does not know what a provider supports: check that with `mail.api.resend("test").check(message)?`.

## When it fails

| What you see | Why |
|---|---|
| `package name mismatch` in `blood pkg add` | Add `--name=mail.html`, `mail.api` or `mail.smtp` |
| `authority approval required` | The `grants` above are missing |
| `'grants' names 'tls' twice` | Keep one grant per target |
| `cannot provide layer ... in a non-entry function` | Layers go in `provide` in `main` or a `test`. Elsewhere use `needs { mail.Mailer }` |
| TLS fails with Mailgun or Postmark's SMTP | Blood only speaks TLS 1.3. For Postmark use `mail.api.postmark` |
| `Rejected` with 401 or 403 | Wrong key, or the sender's domain is not verified there |

Blood is pre-alpha and its TLS code is unaudited. Say so before someone uses this for mail that matters.
