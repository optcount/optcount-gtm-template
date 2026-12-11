# OptCount Cookie Consent: a Google Tag Manager template

A tag template for Google Tag Manager that puts the OptCount cookie banner on a website without pasting anything into
the website's pages. It does inside Tag Manager what OptCount's install code does in a page:

1. If it already ran on this page, it stops.
2. If the install code or the WordPress plugin is already on the page (`window.optcount` exists), it stops: those set
   the defaults themselves.
3. It sets `ads_data_redaction` and `url_passthrough` when those boxes are ticked.
4. It sets the Google Consent Mode defaults: one per row of "Consent defaults by region", then the general one
   (everything denied except `security_storage`), with the wait time.
5. It reads the visitor's stored choice from the `__Host-optcount_consent` cookie (and from `optcount_consent` on a
   page that is not https, or when the site shares one choice across its subdomains), by the same rule as the install
   code: the record must carry this site's key, a choice, and a time above 0 and less than five minutes ahead; the
   newest wins; only `true` counts as granted.
6. With a stored choice it sends the Consent Mode update at once and pushes
   `{event: 'optcount_consent_update', optcount_consent: {preferences, statistics, marketing}}` to `dataLayer`, the
   event the banner script pushes when a visitor makes a choice.
7. It leaves `window.optcount = {bootstrap: 'gtm', consent, granted, signal}` for the banner script. The banner sends
   every later choice through `signal()`, which updates Consent Mode.
8. It loads `https://cdn.optcount.com/s/<site key>/config.js` and `https://cdn.optcount.com/optcount.js`.

One difference from the install code: a template cannot read the browser's Global Privacy Control signal (Tag Manager
allows no permission under `navigator`). The banner script applies that rule itself once it has loaded.

## Fields

| Field | Name in the code | Default | What it does |
|---|---|---|---|
| Site key | `siteKey` | none, required | The key of this website in OptCount: Sites, the website, Install. Must match `^oc_[a-z2-7]{24}$`. |
| Consent defaults by region | `regions` | no rows | A row per region that should start differently: region codes separated by commas (`US-CA`, or `US, CA`) and granted or denied for each of the seven consent types. A row without a region is ignored. |
| Wait for the visitor's choice (milliseconds) | `waitForUpdate` | 500 | Consent Mode's `wait_for_update`. |
| Redact ads data | `adsDataRedaction` | off | Sets `ads_data_redaction`. |
| URL passthrough | `urlPassthrough` | off | Sets `url_passthrough`. |

How OptCount's categories map to Consent Mode: Marketing → `ad_storage`, `ad_user_data`, `ad_personalization`;
Statistics → `analytics_storage`; Preferences → `functionality_storage`, `personalization_storage`;
`security_storage` is always granted.

## Permissions

| Permission | What exactly |
|---|---|
| Logs to console | in debug and preview only |
| Accesses global variables | `optcount` and `dataLayer`, read and write |
| Injects scripts | `https://cdn.optcount.com/optcount.js` and `https://cdn.optcount.com/s/*` |
| Accesses consent state | the seven consent types, write only (the template sets them and never reads them) |
| Reads cookie values | `__Host-optcount_consent` and `optcount_consent` |
| Writes to the data layer | `ads_data_redaction` and `url_passthrough` |
| Reads URL | the protocol only |
| Accesses template storage | (no settings) |

## Importing it

1. In Tag Manager, open Templates. Under Tag Templates choose New, open the menu (three dots), choose Import, pick
   `template.tpl` from this repository (or the file from your website's Install card in OptCount) and save.
2. Open Tags, choose New, pick "OptCount Cookie Consent" and paste the site key.
3. Under Triggering choose "Consent Initialization - All Pages", then save.
4. Check it in Preview, then submit the container.

## Help

- Setting it up: https://optcount.com/help/google-tag-manager/
- Troubleshooting: https://optcount.com/help/google-tag-manager-troubleshooting/
- Google Consent Mode in OptCount: https://optcount.com/help/google-consent-mode/

## License

Apache License 2.0, see `LICENSE`.

