Basic by gkid
* https://api.geokretymap.org/gk/{$gkid}

Full by gkid
* https://api.geokretymap.org/gk/{$gkid}/details

Basic by waypoint
* https://api.geokretymap.org/wpt/{$wpt}

Full by waypoint
* https://api.geokretymap.org/wpt/{$wpt}/details

Basic by gkid **or** waypoint
* https://api.geokretymap.org/gkwpt/{$gkid}/{$wpt}

Full by gkid **or** waypoint
* https://api.geokretymap.org/gkwpt/{$gkid}/{$wpt}/details

Refresh Basic by gkid
* https://api.geokretymap.org/gk/{$gkid}/dirty

Refresh Full by gkid
* https://api.geokretymap.org/gk/{$gkid}/details/dirty

Update from export2 upstream datasource. Last update date is saved in xml. If none found use max (~10days).
* https://api.geokretymap.org/update/gk

Update from export upstream datasource. Last update date is saved in xml. If none found use max (~10days).
* https://api.geokretymap.org/update/gk/details

Update from export2 upstream datasource since manual "modifiedsince".
* https://api.geokretymap.org/update/gk/<modifiedsince>

Alias for Basic by gkid
* https://api.geokretymap.org/export2.php?gkid={$gkid} (deprecated)

Alias for Full by gkid
* https://api.geokretymap.org/export-details.php?gkid={$gkid} (deprecated)
