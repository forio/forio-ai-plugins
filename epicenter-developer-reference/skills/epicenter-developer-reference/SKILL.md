---
name: epicenter-developer-reference
description: Use when building, reviewing, or debugging a Forio Epicenter integration that depends on a published REST endpoint, a request or response field, a required privilege, or a JavaScript call in epicenter-libs.
---

## What does the API accept or return?

For the published v3 or v4 API on forio.com, find the service with `encyclopedia_services` and the exact `METHOD path` with `encyclopedia_operations`. Pass that entry to `encyclopedia_read` to inspect its parameters, request body, responses, or security requirements. For a field defined through a local `$ref`, look in `refs` or read that pointer in the same service.

## What does the JavaScript client send?

When the library tools are available, search for the method with `library_grep` and read its implementation with `library_read`. Use the project's installed `epicenter-libs` release. If the question concerns `latest`, use the returned `source.commit` to pin follow-up reads.

Use the published contract to describe an endpoint, the tagged client source to explain how that release calls it, and an observed request and response to explain what happened on a particular call. If a list is incomplete, follow `next` and check `omitted` before drawing conclusions about what is available. For walkthroughs, see [Forio's developer guides](https://docs.forio.com/llms.txt).
