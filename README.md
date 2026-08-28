# MCP CIMD for Cursor + ElevenLabs

Hosted [OAuth Client ID Metadata Document](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-client-id-metadata-document) so Cursor can connect to ElevenLabs hosted MCP.

ElevenLabs requires CIMD. Cursor does not implement CIMD yet, but it will send a static `CLIENT_ID`. If that value is this HTTPS URL, ElevenLabs fetches the document and completes OAuth.

Do not edit `client_id` unless the public URL changes.
