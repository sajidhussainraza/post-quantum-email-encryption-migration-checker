# Checks

## Email crypto not inventoried

Key `email_crypto_inventoried`, severity critical, weight 20. Unknown S/MIME and PGP usage cannot be migrated. Fix: Inventory algorithms, keys and encrypted flows.

## Gateway lacks post-quantum support

Key `gateway_pqc_support`, severity critical, weight 16. Gateways that cannot negotiate PQC pin the estate to classical. Fix: Confirm gateway roadmap for ML-KEM hybrid encryption.

## Archive re-encryption not planned

Key `archive_reencryption_planned`, severity high, weight 14. Stored mail stays decryptable by future quantum attack. Fix: Plan re-encryption or re-wrapping of archives.

## Key discovery not ready

Key `key_discovery_ready`, severity high, weight 12. New key types fail without directory support. Fix: Test certificate and key discovery for PQC keys.

## Interoperability not tested

Key `interop_tested`, severity high, weight 12. Partner gateways reject unfamiliar algorithms silently. Fix: Test hybrid mail exchange with key partners.

## Fallback policy not defined

Key `fallback_policy_defined`, severity medium, weight 10. Silent classical fallback removes the protection. Fix: Define and alert on classical-only fallback.

## Client support not verified

Key `user_client_support`, severity medium, weight 10. Desktop and mobile clients lag gateway capability. Fix: Verify client support across the device estate.

## Migration timeline not documented

Key `migration_timeline_documented`, severity low, weight 6. Undated mail migration slips past archive risk. Fix: Document phases, owners and dates.
