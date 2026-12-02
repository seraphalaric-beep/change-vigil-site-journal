# WordPress Directory review — 1.2.5 candidate

Do not submit before checks pass. Review dated 2026-11-29, submitted 1.2.4.

Static source inspection: two menu positions removed; route permission helpers now explicitly check login and WordPress capabilities; read-only and manager route assignments preserved. Twilio terms/privacy URLs opened successfully. No live WordPress, migration, Plugin Check, or PHP lint results available yet. CI must package and run regression tests. Manual: upgrade existing copies, confirm decrypted downloads match originals, simulate storage failures, verify privacy erasure, check direct HTTP requests on Apache/Nginx, delegated roles and multisite, verify live Twilio and Slack test only with consent. Do not send reviewer email or upload plugin until authorised.
