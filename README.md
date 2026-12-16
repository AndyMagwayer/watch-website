# watch-website

## Troubleshoot missing watch photos

Some slides in [`index.html`](index.html) request photos over plain HTTP. When the page is hosted over HTTPS, the browser may upgrade or block those requests. If navigation still works but photos disappear, first check the failed requests and replace broken sources with authorized HTTPS assets.
