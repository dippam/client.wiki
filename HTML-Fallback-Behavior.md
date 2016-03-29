# Search

Users must submit the search form by clicking a submit button, or entering [RET] in the Search Query box.

- Search Query 'q': encoded into URI, e.g. /search/:q
- Facets:
  - User checks a Facet checkbox.
  - Checked Facets are included in HTTP querystring or POST request.
  - No Facet means all Facets.

## Discussion

Prefer querystring over POST request.  Dynamic clients too -- allows bookmarking.