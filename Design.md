## Architecture
Two components: Extension, Backend API

## App flow

1. User can register a monitor for a region of a website.
  * Extension lets user specify the region to monitor.
  * During region selection, extension shows existing monitor regions to help users cluster their regions.
    * extension access /urls/{url} to fetch region data
  * After selection, extension registers the region with backend: { url, region, hash }
2. When user enters a monitored website
  * Extension has a list of monitored websites with regions in local storage.
  * Extension will compute all hashes of regions in this website, once it finds a change, it should report to backend with new hash value.
  * Backend will publish this change event on events page
3. Extension would periodically check with a single event page (keep it simple first)
  * If it finds an event related to its user, notify(badge) user.

## Extension Design
(todo)

## Backend API

    GET /urls/{url} - {regions: [{index, hash}, {index, hash}...]}
    POST /urls/{url} with { regions: [{index, hash}] }
    PUT /urls/{url} with { regions: [{index, hash}] }   # semantic: update only, no need for patch
    
    GET /events/latest - { data: [ {id, url, index, hash} ], paging: { start, end, next, prev } }
    GET /events?start_at=xxx

## Issues

* Scalability
  * To reduce amount of monitoring space, we assume that user(extension) check updates for others only if the user also subscribes on same website.
  * Xiaoyu's idea: introduce centralized task distribution in the future.
  * Meng: We can make server publish least updated monitor and make extension automatically perform checking on the background.

* User system: since it's just a prototype, let's just ignore this part.

## Future works
* Server will scan old monitor itself to prevent starvation
* cache change events