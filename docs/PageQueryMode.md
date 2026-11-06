# PageQueryMode

How a domain's own list of query parameters is read.  The built-in list covers parameters a named vendor owns, and nothing else is safe to drop for every site at once: `?variant=`, `?p=` and `?lang=` really do identify different pages on the sites that use them. Which way round a domain wants its own list is therefore the domain's call.

## Enum

* `BLOCKLIST` (value: `'blocklist'`)

* `ALLOWLIST` (value: `'allowlist'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


