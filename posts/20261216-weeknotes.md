Title: Weeknotes (2026 week 51)
Categories: Django, Programming, Weeknotes

## The feincms3 API story continues

[feincms3-api](https://pypi.org/project/feincms3-api/) and [feincms3-api-cli](https://pypi.org/project/feincms3-api-cli/) have both received updates in the last four weeks, the CLI much less than the API itself.

The server side was changed to disambiguate resources (models) from the API's own functionality; for example a token resource and the login tokens themselves were in the same namespace. Now, resources are clearly separate, and they also use the `app_label.model_name` identification which Django likes to use. The broken way of automatically pluralizing model names is gone. Tree-shaped nodes are supported better, not just pages but general tree nodes using django-tree-queries.

The CLI was last released one day [after the last post](https://406.ch/writing/weeknotes-2026-week-47/). The changes were that `f3api` can now manage the tokens itself, and it especially followed the server side disambiguation of resources and nouns used by the API or CLI itself.

Four weeks ago I announced the API as experimental, but in the intervening time I have gained more confidence that the design is sound.

## A new and refreshed style for the Django administration interface

![Django admin index styled by django-fhadmin, with apps grouped into sections](/assets/20261216-fhadmin.png)

[django-fhadmin](https://github.com/feinheit/django-fhadmin) ships a customized Django administration look and a better configuration language for putting the apps and models into groups.

[django-admin-ordering](https://pypi.org/project/django-admin-ordering/) and several other apps have received updates to follow Django's stock styles better, which also helps when those styles are overridden by django-fhadmin.
django-fhadmin brings back the more compact changeform view (which is slightly less accessible, but so much better for dense admin pages), and also ships a quick panel that can be opened by clicking on the header and which allows directly jumping to a different app, not unlike the navigation sidebar Django admin has, but nicer looking and supporting the grouping of apps visible in the screenshot above. This doesn't look like much in the screenshot, but when you have a dozen apps with several models each the better organization added by this really starts paying off.

## django-tree-queries now supports more tree validation

[django-tree-queries](https://pypi.org/project/django-tree-queries/) has gained support for running validators on the tree. From the start it has validated that the tree does not contain cycles (which would make it a graph), or said differently, a node cannot be the parent of any of its ancestors. Now, it also supports tree rules, for example to warn when a page appears in an unexpected place in the page tree.


## speckenv and outage tolerant caches

[speckenv 8.1](https://pypi.org/project/speckenv/) switches the generated `STORAGES` configuration from django-s3-storage to django-storages. The reason for this is that the latter allows more easily configuring `request_checksum_calculation="when_required"` when using an S3-compatible storage service which doesn't use exactly the same features. It also ships a new Redis cache backend which treats an unreachable cache as an empty cache instead of causing internal server errors for reads. Writes still raise errors because silently ignoring a `.delete()` or `.incr()` could potentially be superbad.


## django-content-editor

[django-content-editor 11](https://pypi.org/project/django-content-editor/) has received a visual upgrade which makes it easier to view containers. The frontend code has also been optimized a lot -- pages with many plugins now render much faster in the admin interface.


## django-json-schema-editor

The [django-json-schema-editor](https://pypi.org/project/django-json-schema-editor/) now also supports the [Jedison](https://germanbisurgi.github.io/jedison-docs/) JSON editor which is written and maintained by the same people as the old json-editor package. Jedison loads faster and looks slightly nicer and doesn't have some of the bugs which aren't fixed anymore in the json-editor. Since recent versions Jedison supports object tables, which was the feature I had been waiting on before switching.


## django-curtains

[django-curtains](https://pypi.org/project/django-curtains/) ships middlewares to hide websites in development from prying eyes. It has supported `only_staff`, `basic_auth` and `ip_networks` for a long time. Some enterprise deployments of web browsers disallow using basic authorization (probably for fear of users typing their passwords into the wrong window?) and so django-curtains now also ships the `speakeasy` curtain which uses an HTML page and a single password input for getting temporary access to the previewing functionality.


## django-tripwire

The new [django-tripwire](https://pypi.org/project/django-tripwire/) app detects vulnerability scanners and temporarily bans their IP after a few strikes. Strikes are given when a client sends URLs no reasonable Django installation answers on, such as `/.env`, `/.git/config`, `/wp-admin/`. It also counts NUL bytes in request paths, I've never seen a single legitimate use of such bytes.


## feincms3 and automatic redirects

[feincms3](https://pypi.org/project/feincms3/) has started shipping `feincms3.redirects` in 7.3, which supports automatically tracking the URL of Django models and redirecting to the new location if it changes. This app replaces django-historylinks or django-simple-history in our websites. The following releases have all added functionality from real world websites and webapps into feincms3 so that it can be reused, developed and tested in a single place.


## Other releases

- [django-mptt 0.22](https://pypi.org/project/django-mptt/) fixes a few bugs in the previous release. Upgrade if you're still using django-mptt.
- [html-sanitizer 2.8](https://pypi.org/project/html-sanitizer/) fixes a denial of service vulnerability where the sanitizer could be tricked into running with quadratic time.
- [django-prune-uploads 0.4](https://pypi.org/project/django-prune-uploads/) has gained support for `django-storages`, not just `django-s3-storage`.
- [django-prose-editor 0.32](https://pypi.org/project/django-prose-editor/) is a continuation of the work, without large new features.
- [django-authlib 0.24a2](https://pypi.org/project/django-authlib/) ships a reusable `OIDCClient` which supports PKCE and nonces; the existing Microsoft and Google clients build on that.
- [django-imagefield 0.28](https://pypi.org/project/django-imagefield/) adds AVIF support, `process_imagefields` on newer Python versions, immediately adds a preview when selecting a new file to upload, and adds better handling of color profiles.
- [django-js-asset 6.0a2](https://pypi.org/project/django-js-asset/) removes all the compatibility code for the old django-js-asset, and only ships what Django itself doesn't support and what's needed for importmap and CSP support.
- [django-cabinet 0.26](https://pypi.org/project/django-cabinet/) adds support for favorite folders (saved client-side).
- [feincms 26.12.1](https://pypi.org/project/feincms/) fixes bugs reported by LLM security scanners.
