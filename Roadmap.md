This page lists various enhancements or features that are being considered for inclusion in future development of this addon. This is not yet an authoritative list and subject to change.

## Testing

* unit tests for fragments that are actually unit test-able
* integration tests verifying web scripts don't fail and JSON-response web scripts return expected results
* user interface tests verifying the tool HTML UI behaves / operates as expected

## Repository-tier

* Workflow overviews / metrics allowing simplified view on completed and active workflows, current task assignents and states of task / workflow variables (i.e. read-only features of the workflow console in a more user-friendly style, better visualisations and cross-linking)
* Cache metrics allowing simple view into cache fill ratio and access statistics (Community Edition uses Guava (Google) caches sinces 5.0 which includes statistics compared to the simple LRU maps used before - unfortunately the cache is hidden away in internal / private state, so a somewhat dirty approach may be needed until Alfresco can be convinced to expose it better)
* Aggregated and Subsystem configuration views (specifically for "effective" properties) - to some extent this might end up being similar to the administration views already available in Enterprise Edition minus the editable bits (as long as Community Edition does not support dynamic reconfiguration, which would likely be simple to add too)
* Migrate thread sampling / profiling tools from Antonio Solers addon, but completely refactor visualisation using proper HTML 5 canvas or JS-based drawing
* View of installed modules, their dependencies and status of associated module components

## Share-tier

* Log4J settings tool similar to Repository-tier in Share administration console
* View of installed modules (using Share manifest-based metadata)