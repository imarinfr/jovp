# D5 OPI protocol specification

Status: Deferred (OPI work comes after the native JOVP conversion) · Protocol version: · Owner:

The JSON Schema files in `specs/opi/` are the source of truth. This page explains them; tests
validate real messages against the same schemas.

## 1. Transport
TCP, framing, encoding, connection lifecycle, timeouts.

## 2. Versioning
How client and server agree a protocol version; compatibility rules.

## 3. Messages
One subsection per command (`opiInitialise`, `opiSetup`, `opiPresent`, `opiQueryDevice`,
`opiClose`, ...):

### `<command>`
- Purpose:
- Request fields: name · type · unit · range · required · default
- Response fields: name · type · unit
- Errors:
- Example request and response:

## 4. Enumerations
Names exposed to R (eye, stimulus type, texture, envelope, ...). Renaming is a breaking change.

## 5. Change history
| Version | Date | Change | Breaking |
| --- | --- | --- | --- |
