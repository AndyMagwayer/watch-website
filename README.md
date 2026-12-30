# watch-website

Source: [entry page](index.html).

## Separate section links from the mobile navigation framework

The section links in [index.html](index.html) reference matching IDs (`about`, `portfolio`, `collections`, `contact`), so their anchors are independent of the Bootstrap-style navbar toggle. The latter needs a compatible collapse controller, which is not attached here. Compare ordinary section navigation with the collapsed menu explicitly; a functioning anchor alone does not prove the mobile menu works.
