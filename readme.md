# Voicemail Processing System

> **Archived.** This was my first programming project. I learned a lot since
> then, so I switched the architecture and I'm not releasing or maintaining
> this code further.
>
> Instead of a PHP pipe plus all that per-user extension mapping, Voicemail Pro
> now just points its email at our Postfix server. Postfix hands only that
> traffic to a Python content filter (`vm-transcribe` / `vmpipe`) that uses
> Gemini structured JSON. Recipients stay whoever Voicemail Pro already
> addressed. Less hassle, simpler, nothing breaks. That code is not in this
> repository. I would be happy to help if needed.

**Teach your old PBX phone system new tricks.** Transcribe `.wav` voicemails
into text and generate smart summaries using Google's Gemini AI.

---

## Current architecture (not in this repo)

Voicemail Pro still emails the `.wav` as usual. Instead of a PHP pipe on shared
hosting, the message is accepted by an internal Postfix server and, for the
Voicemail Pro host only, handed to a Python content-filter pipe.

```
Avaya IP Office / Voicemail Pro
        |  SMTP (WAV attached)
        v
Internal Postfix
        |  client access map → FILTER vmpipe  (Voicemail Pro host only)
        v
vmpipe  (Python)
        |  Gemini 2.5 Flash, structured JSON
        v
sendmail -G  (re-inject, skips the filter so it cannot loop)
        v
Original envelope recipient(s)
```

### What the new system does

- **Postfix content filter** — `vmpipe` pipe transport; only the Voicemail Pro
  client is filtered. Other SMTP clients on the relay are left alone.
- **Structured JSON from Gemini** — one request returns transcription, summary,
  department (`Sales` / `Service` / `Parts` / `Other`), and caller name.
  The model is instructed not to invent details that aren't in the audio.
- **HTML voicemail email** — mobile-friendly template with summary and
  transcription sections; original WAV kept as an attachment.
- **Keeps the original recipients** — uses the envelope recipients (falls back
  to `To:`). It does **not** remap by extension the way the PHP scripts did.
- **Fail-open** — if processing throws, the original message is forwarded
  unmodified and an error notice is sent. Gemini failure still forwards, with
  a "transcription unavailable" note. Empty input or no recipients notifies
  and exits non-zero (Postfix will then bounce to the original envelope sender).
- **Loop guards** — re-injects with `sendmail -G -i` so the content filter is
  not applied again. Outbound mail is tagged `Auto-Submitted: auto-generated`
  and `X-VM-Transcribe: processed`. Inbound auto-replies / vacation messages
  are skipped.
- **Config via environment** — From name/address, Reply-To, error recipient,
  Gemini model, and max audio size. API key stays out of the script.
- **Logging** — ingest log plus a simple per-message line (CID, department,
  whether Gemini succeeded, recipients). `--dry-run` writes `.eml` files
  instead of sending.
- **No SiteGround pipe, no Gmail API, no Google Groups** for the production path.

Bounces follow the **envelope sender** (the original Voicemail Pro sender, not
the display `From:`). They do not re-enter `vmpipe` unless that DSN is
submitted from the Voicemail Pro client. A one-way SMTP setup (Pro sends, does
not receive) avoids that path.

---

## Historical PHP implementation (this repository)

Compatible with Avaya IP Office R12, Voicemail Pro, SiteGround shared hosting,
and the Google Gemini API.

### Features (PHP)

- Audio transcription and call summarization via Gemini
- Extension and caller-name mapping to recipients
- Department identification in `transcribe-departments.php` (Sales, Service, Parts, Other)
- Mobile-friendly HTML email with the original WAV attached
- Auto-reply detection
- Fallback to admin if no extension/name match
- Advanced variant used Gmail API to avoid Google Groups spam filtering

### Requirements (PHP)

**Basic (`transcribe.php`)**

- PHP 7.4+, cURL, Gemini API key
- Avaya IP Office R12 with Voicemail Pro
- SiteGround (or similar) with email pipe

**Advanced (`transcribe-departments.php`)**

- All of the above
- Gmail API credentials
- Google Groups (optional, for department routing)

### Installation (historical)

1. Copy `transcribe.php` or `transcribe-departments.php` to the server (`chmod 755`)
2. Set the Gemini API key, `$extensions` map, From/Reply-To headers, and admin error address
3. Point every user's Voicemail Pro email at the single pipe address
4. cPanel forwarder: `vm@yourdomain.com` → `|/usr/local/bin/php -q /path/to/transcribe.php`

Voicemail Pro SMTP in this design was SiteGround (`mail.yourdomain.com`, port
465/587, auth). That is **not** how production works now.

Manual test:

```bash
cat sample_email.txt | php transcribe.php
```

### Extension mapping and subject patterns (PHP only)

Internal calls map 4-digit extensions. DID calls map caller names (Avaya
truncates names to 15 characters). Unmatched mail goes to admin.

Subjects looked like:

- `Voicemail Message (John Doe > 8040) From:2251`
- `Voicemail Message (John Doe) From:2251`
- `John Doe From:2251`

### Configuration (historical PHP)

**Gemini API key**

```php
$GEMINI_API_KEY = 'your_actual_gemini_api_key_here';
```

**Extension mapping and error mail**

```php
mail('admin@yourcompany.com', 'Voicemail Processor Error', ...);

$extensions = [
    // Extension numbers (for internal calls)
    '8009' => 'user1@yourcompany.com',
    '8070' => 'user2@yourcompany.com',
    '8040' => 'admin@yourcompany.com',
    '3101' => 'service@yourcompany.com',

    // Caller names (for DID calls - max 15 characters)
    'John Smith' => 'john.smith@yourcompany.com',
    'Jane Doe' => 'jane.doe@yourcompany.com',
    'Service Dept' => 'service@yourcompany.com',
    'Manager' => 'manager@yourcompany.com',
];
```

**Email headers**

```php
$headers = [
    "From: Voicemail System <vm@yourdomain.com>",
    "Reply-To: transcribe@yourdomain.com",
    // ...
];
```

### Avaya IP Office R12 + Voicemail Pro setup (historical)

1. IP Office Manager → Voicemail Pro → Email Settings
2. SMTP to SiteGround: `mail.yourdomain.com`, port `465` (SSL) or `587` (TLS), authentication on
3. **Every user** → Voicemail Settings → voicemail email = the single pipe address (e.g. `vm@yourdomain.com`). One-X portal can cause issues if this is split across addresses.
4. cPanel Email Forwarders: pipe that address to the PHP script
5. `chmod 755 transcribe.php`

The script then routed to individual recipients from `$extensions`. All voicemails still had to hit the same pipe address first.

### Output format (PHP)

HTML email with call summary (caller, purpose, action items), full transcription, original WAV attachment, mobile-friendly layout.

### Error handling (PHP)

- Skips auto-reply / vacation messages
- Handles API errors
- Notifies admin on error
- Validates audio size and format

### Troubleshooting (PHP / SiteGround era)

1. **"Pipe goes to space"** — output buffering or complex email construction
2. **API key errors** — invalid Gemini key or permissions
3. **HTML / attachment issues** — server HTML support; audio encoding
4. **Avaya not sending** — Voicemail Pro SMTP, SiteGround credentials, try 587 vs 465
5. **Extension mapping** — map both 4-digit extensions and names ≤ 15 characters; test internal and DID
6. **Voicemails not reaching the script** — every user profile must use the same pipe address
7. **SiteGround** — PHP path, forwarder, `chmod 755`, memory limits on large WAVs

Debug:

```bash
tail -f /home/customer/www/yourdomain.com/logs/error.log
```

Or use the cPanel Error Logs section.

---

## Security

- Never commit API keys. Use environment variables.
- Rotate keys and watch Gemini usage/cost.

## License

Historical reference only. Comply with Google Gemini API terms if you reuse any of this.

## Status

Archived. no further releases. Production is the Postfix +
Python `vm-transcribe` system described at the top, which is not published here.
