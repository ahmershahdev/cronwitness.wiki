# Security and website checks

## Public website

The site serves static documentation over HTTPS. It has no account session, forms, or state-changing routes.
The HTML uses a hash-based content security policy for its structured data. CSS and image names include content
hashes, so a changed asset receives a new URL. [Static content security policy guidance](https://developer.mozilla.org/en-US/docs/Web/Security/Practical_implementation_guides/CSP)

The public deployment includes canonical links, Open Graph and social cards, an installation breadcrumb,
structured application data, a sitemap, and the two LLM text files. The project-level robots file is available
in the site directory. Search engine crawlers look for robots rules at the hostname root.

GitHub Pages supplies the public edge and TLS. The Docker origin sets its own response headers and request
limits. Website load tests run only inside the isolated Docker network.

## Tests

| Check | Coverage |
| --- | --- |
| Playwright | Three isolated Chromium users visit the site with desktop, narrow desktop, and mobile viewports. |
| Smoke and load | Read-only routes, hashed assets and ETags, missing documents, a steady request sample, HTTP 429 during a burst, and recovery. |
| Headlamp | The compiled plugin is exercised in kind with read-only access to Witnesses and CronJobs. |
| Dependency audit | The originally reported eight CronWitness alerts are fixed. The current npm audit is clean. |
| History API | Responses are private and non-storable. Three concurrent writes of one run converge on the same stored result. |

## Data access

History queries bind values through SQLAlchemy. The SQL checks quote table and column identifiers, use read-only
transactions, and require scoped credentials. Keep the history API private, and use an authenticating gateway
with scoped access for any external deployment. [Project security policy](https://github.com/ahmershahdev/cronwitness/security/policy)
