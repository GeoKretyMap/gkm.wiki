| Endpoint | Description | Access | Example |
| --- | --- | --- | --- |
| /gk/{$gkid} | Basic by gkid | public | https://api.geokretymap.org/gk/46464 |
| /gk/{$gkid}/details | Full by gkid | public | https://api.geokretymap.org/gk/46464/details |
| /wpt/{$wpt} | Basic by waypoint | public | https://api.geokretymap.org/wpt/GC5BRQK |
| /wpt/{$wpt}/details | Full by waypoint | public | https://api.geokretymap.org/wpt/GC5BRQK/details |
| /gkwpt/{$gkid}/{$wpt} | Basic by gkid **or** waypoint | public | https://api.geokretymap.org/gkwpt/46464/GC5BRQK |
| /gkwpt/{$gkid}/{$wpt}/details | Full by gkid **or** waypoint | public | https://api.geokretymap.org/gkwpt/46464/GC5BRQK/details |
| /gk/{$gkid}/dirty | Refresh by gkid | public | https://api.geokretymap.org/gk/46464/dirty |
| /gk/{$gkid}/details/dirty | Refresh by gkid | public | https://api.geokretymap.org/gk/46464/details/dirty |
| /fetch | Fetch updated GK from geokrety.org (limit 10 days) | private | https://api.geokretymap.org/fetch |
| /fetch/details | Fetch updated GK details from geokrety.org | private | https://api.geokretymap.org/fetch/details |
| /merge | Merge updated GK from pending to prod. Also export as a single file the detailed view. | private | https://api.geokretymap.org/merge |
| /merge/details | Merge updated GK details from pending to prod. Also export as a single file the detailed view. | private | https://api.geokretymap.org/merge/details |
| /export2.php?gkid={$gkid} | Alias for Basic by gkid. (deprecated) | public | https://api.geokretymap.org/export2.php?gkid=46464 |
| /export-details.php?gkid={$gkid} | Alias for Full by gkid. (deprecated) | public | https://api.geokretymap.org/export-details.php?gkid=46464 |
| /optimize | Optimize / compress the `geokrety` database | private | https://api.geokretymap.org/optimize |
| /optimize/details | Optimize / compress the `geokrety-details` database | private | https://api.geokretymap.org/optimize/details |


