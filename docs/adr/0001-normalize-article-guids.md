# Normalize URL GUIDs before storing Articles

For future Article inserts, normalize absolute HTTP/HTTPS GUIDs using WHATWG URL parsing and serialization, regardless of RSS `isPermaLink`. Then collapse consecutive slashes only at the start of the parsed path: `https://example.com///a//b` becomes `https://example.com/a//b`. This additional deduplication rule treats leading empty path segments as equivalent while preserving internal empty segments. Other schemes, relative references, and parse failures retain their original GUID values.

WHATWG behavior matches browser URL handling and avoids maintaining a separate RFC 3986 normalizer. We deliberately do not add RFC percent-encoding normalization, remove query parameters or fragments, or change Article links. See the [WHATWG URL Standard](https://url.spec.whatwg.org/) for parsing and serialization rules.

Existing GUIDs are not rewritten: a backfill would require resolving collisions and deciding which Article state to retain. The existing global GUID uniqueness and ignore-on-conflict behavior remain in effect. Normalization can therefore suppress a later Article across Seeds, while an old unnormalized GUID can still coexist with its normalized form. Servers may distinguish leading empty path segments; the slash rule deliberately treats those GUIDs as the same Article.
