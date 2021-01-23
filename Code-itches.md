Things that are _itchy_ about the code base that should probably be addressed at some point but don't have their own issues yet.

- `ScholarshipAmount` sets `min` and `max` all the time even when they're 0. Maybe we should require they either be > 0 or blank/missing. This way we can save some storage/network data.
- Maybe `ScholarshipAmount` should just be an interface and nothing else with helper related functions. 