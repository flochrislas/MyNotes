
Use "bangs" to search from other sites.
Ex: "!g keyword" search on Google, "!r keyword" search on reddit etc...
https://duckduckgo.com/bangs

Regular operators:
https://duckduckgo.com/duckduckgo-help-pages/results/syntax/
### Search Operators

|Example|Result|
|---|---|
|`cats dogs`|Results about cats or dogs|
|`"cats and dogs"`|Results for exact term "cats and dogs". If no or few results are found, we'll try to show related results.|
|`~"cats and dogs"`|Experimental syntax: more results that are semantically similar to "cats and dogs", like "cats & dogs" and "dogs and cats" in addition to "cats and dogs".|
|`cats -dogs`|Fewer dogs in results|
|`cats +dogs`|More dogs in results|
|`cats filetype:pdf`|PDFs about cats. Supported file types: pdf, doc(x), xls(x), ppt(x), html|
|`dogs site:example.com`|Pages about dogs from example.com|
|`cats -site:example.com`|Pages about cats, excluding example.com|
|`intitle:dogs`|Page title includes the word "dogs"|
|`inurl:cats`|Page URL includes the word "cats"|

There seem to be no API. The only way is to screen scrape https://duckduckgo.com/html/?q={search_terms}