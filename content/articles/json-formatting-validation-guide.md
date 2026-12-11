---
title: "JSON Done Right: Syntax, Validation and the Mistakes That Break APIs"
seoTitle: "JSON Done Right: Syntax, Validation and Common API Mistakes"
description: "A practical guide to JSON: the exact syntax rules, the most common errors and how to fix them, validating with JSON Schema, and handling JSON in Java."
date: 2026-12-11
weight: 23
category: "Developer Workflow"
thumbnail: "/images/articles/json-formatting-validation-guide.svg"
icon: "braces"
area: "tools"
author: "Srikanth"
---

JSON (JavaScript Object Notation) is the default data format of the web. REST APIs, configuration files, logs, message queues and browser storage all speak it. It looks simple, and it is, but its strictness surprises people. A single trailing comma can take down a deployment, and a large number can lose precision without any error.

This guide covers the rules, the common failures, and good habits for working with JSON in real projects.

## The syntax rules, precisely

JSON has exactly six value types:

| Type | Example |
|---|---|
| Object | `{"name": "CSRGO", "free": true}` |
| Array | `[1, 2, 3]` |
| String | `"hello"` |
| Number | `42`, `-3.14`, `1.5e10` |
| Boolean | `true`, `false` |
| Null | `null` |

And a short list of strict rules:

- **Keys must be strings in double quotes.** `{name: "x"}` and `{'name': "x"}` are both invalid.
- **Strings use double quotes only.** Single quotes are not allowed.
- **No trailing commas.** `[1, 2, 3,]` is invalid.
- **No comments.** Neither `//` nor `/* */` is part of JSON.
- **Numbers cannot have leading zeros** (`007`), a leading `+`, or be `NaN` or `Infinity`.
- **Special characters in strings must be escaped**: `\"`, `\\`, `\n`, `\t`, and control characters as `\uXXXX`.

Many of these rules exist because JSON is often written by hand but always read by machines, and strict rules mean every parser agrees.

## The most common errors and how to fix them

### 1. Trailing commas

```json
{
  "id": 1,
  "name": "Two Sum",
}
```

This is valid JavaScript but invalid JSON. Remove the comma after the last property. A formatter that reports the exact line and column makes this a ten-second fix.

### 2. Single quotes or unquoted keys

Code copied from a JavaScript object literal often looks like `{id: 1, 'name': 'x'}`. Convert every key and string to double quotes.

### 3. Comments in configuration files

If you need comments in configuration, use a format designed for it, such as YAML or TOML, or a documented variant like JSONC that your tool explicitly supports. Do not ship comments to a strict JSON parser.

### 4. Unescaped characters

A Windows path such as `"C:\new\test"` contains `\n` and `\t`, which a parser reads as a newline and a tab. Escape backslashes: `"C:\\new\\test"`.

### 5. Large numbers losing precision

JSON itself does not limit number size, but JavaScript parses every number as a 64-bit floating-point value, which can represent integers exactly only up to 2⁵³ − 1 (9,007,199,254,740,991). IDs larger than that, such as some database or social media IDs, silently change when parsed in a browser. **Send large IDs as strings.**

### 6. Encoding problems

JSON text should be UTF-8. If you see characters like `Ã©` where `é` should be, something along the way decoded UTF-8 bytes as a different character set. Set `Content-Type: application/json; charset=utf-8` on responses and read files as UTF-8 explicitly.

## Formatting: pretty versus minified

The same data can be written in two ways:

- **Pretty-printed**, with indentation and line breaks, is easy for humans to read and diff in code review.
- **Minified**, with all unnecessary whitespace removed, is smaller and is what APIs usually send over the network.

Neither is more "correct". Keep configuration files pretty-printed in version control, and let your server minify responses. The [JSON Formatter](https://tools.csrgo.com/tools/json-formatter/) can do both, validates as it formats, and runs entirely in your browser, so API responses containing tokens or personal data never leave your machine.

## Validating structure with JSON Schema

Syntax validation only tells you the JSON is well-formed. It does not tell you that `price` is a positive number or that `email` is present. For that, use **JSON Schema**, a standard vocabulary for describing the expected shape of JSON documents:

```json
{
  "type": "object",
  "required": ["id", "email"],
  "properties": {
    "id": { "type": "string" },
    "email": { "type": "string", "format": "email" },
    "age": { "type": "integer", "minimum": 0 }
  },
  "additionalProperties": false
}
```

Schemas are useful in three places: validating incoming API requests, validating configuration at application start-up so mistakes fail fast, and generating documentation and client code. OpenAPI specifications use a dialect of JSON Schema to describe request and response bodies.

## Working with JSON in Java

Most Java projects use **Jackson**, which Spring Boot includes by default.

```java
ObjectMapper mapper = new ObjectMapper();

// JSON → Java object
Problem p = mapper.readValue(json, Problem.class);

// Java object → JSON (pretty-printed)
String out = mapper.writerWithDefaultPrettyPrinter().writeValueAsString(p);
```

Good habits:

- **Reuse one `ObjectMapper`.** It is thread-safe after configuration and relatively expensive to create.
- **Decide how to handle unknown properties.** Failing on unknown fields catches typos; ignoring them (`FAIL_ON_UNKNOWN_PROPERTIES` set to false) lets clients evolve without breaking you. Choose deliberately.
- **Use `java.time` types for dates** with the JavaTimeModule, and exchange dates as ISO-8601 strings such as `2026-12-11T10:15:30Z`.
- **Use `BigDecimal` for money**, never `double`.
- **Validate input** with Bean Validation annotations (`@NotNull`, `@Email`, `@Min`) on your request DTOs.

## Security considerations

- **Never build JSON by string concatenation.** User input containing a quote will break the structure, or worse, inject extra fields. Always serialise with a library.
- **Limit request body size** to protect your server from very large payloads.
- **Be careful with polymorphic deserialisation.** Jackson's default typing features, if enabled carelessly, have historically allowed attackers to instantiate unexpected classes. Keep them off unless you need them, and use an allowlist if you do.
- **Do not paste production secrets into online tools** that send data to a server. Use tools that process data locally.

## A quick checklist

1. Double-quoted keys and strings, no trailing commas, no comments.
2. Escape backslashes and control characters.
3. Send very large integers as strings.
4. Use UTF-8 everywhere.
5. Validate structure with JSON Schema or Bean Validation, not just syntax.
6. Serialise with a library, never by hand.

JSON's strictness is a feature: it is what lets thousands of different systems exchange data reliably. Once these rules become habit, most JSON errors take seconds to fix. Related tools you may find useful are the [SQL Formatter](https://tools.csrgo.com/tools/sql-formatter/) and the [Markdown to HTML converter](https://tools.csrgo.com/tools/markdown-to-html-converter/).
