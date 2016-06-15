# geokrety.org

There are many available methods to obtain informations from geokrety.org. But none of them permit:
* full synchronization with all available data
* incremental synchronization with all available data
* partial syn are limited to 10 days
* not sure if export methods show updated data (description, log, logtype...)
* `export2.php` doesn't provide just created Geokrety

Those tables show which information is available per method.

_The most effective method of synchronization in term of data completeness seems to be a combination of page crawling coupled with csv moves exports._ Does this imply more load on geokrety.org server than using export.php?

## Standard
| field | page crawling | export2.php | export.php | export_oc.php | GPX | csv |
| --- | --- | --- | --- | --- | --- | --- |
| gkid               | X | X | X | X | X | X |
| name               | X | X | X | X |   |   |
| waypoint           | X | X | X | X | X | X |
| missing            | X |   | X |   |   |   |
| distancetravelled  | X | X | X | X |   |   |
| state              | X | X | X | X |   |   |
| image avatar uri   | X | X |   |   |   |   |
| last_pos_id        | ? | X |   |   |   |   |
| last_log_id        | X | X | X |   |   | X |


## Details
| field | parge parsing | export2.php | export.php | export_oc.php | GPX | csv |
| --- | --- | --- | --- | --- | --- | --- |
| gkid               | X | X | X | X | X |   |
| description        | X |   | X |   |   |   |
| owner id           | X | X | X |   |   |   |
| owner name         | X |   | X |   |   |   |
| datecreated        |   |   | X |   |   |   |
| places             | X |   |   |   |   |   |
| position latitude  |   | X | X | X | X | X |
| position longitude |   | X | X | X | X | X |
| type id            | X | X | X |   |   |   |
| type name          | X |   | X |   |   |   |
| image title        | X |   |   |   |   |   |
| image uri          | X |   |   |   |   |   |
| image avatar title | X |   |   |   |   |   |
| votes              | X |   |   |   |   |   |

## Moves
| field | parge parsing | export2.php | export.php | export_oc.php | GPX | csv |
| --- | --- | --- | --- | --- | --- | --- |
| ALL LOGS                | X |   |   |   |   |   |
| UPDATES LOGS            |   |   |   |   |   |   |
| id                      | X |   | X |   |   | X |
| position latitude       |   |   | X |   | X | X |
| position longitude      |   |   | X |   | X | X |
| wpt                     | X |   | X |   | X | X |
| date moved              | X |   | X |   | X | X |
| date logged             |   |   | X |   |   |   |
| user id                 | X |   | X |   |   |   |
| user name               | X |   | X |   |   |   |
| application using (api) | X |   |   |   |   |   |
| application name        | X |   |   |   |   |   |
| message                 | X |   | X |   |   | X |
| logtype id              | X |   | X |   |   | X |
| logtype name            | X |   | X |   |   |   |
| distancetravelled unit  | X |   |   |   |   |   |
| distancetravelled value | X |   |   |   |   | X |
| country                 | X |   |   |   | X | X |


## Moves comments
| field | parge parsing | export2.php | export.php | export_oc.php | GPX | csv |
| --- | --- | --- | --- | --- | --- | --- |
| comment                 | X |   |   |   |   |   |
| type                    | X |   |   |   |   |   |


# Synchronization strategy
## Basic

1. Regularly download from `export2.php` (check minimum interval, with internal timestamp)
1. Insert current date into new nodes
1. Insert or Replace node in `basic` database
1. _Push_ found `gkid` in `pending` database
1. Save current timestamp into `basic` database

## Full
2. Regularly _pop_ (as read) a `gkid` from `pending` database (check minimum interval, with internal timestamp)
2. Load geokrety from `full` database
2. Crawl geokrety page
2. If last move is NOT in crawled page
2. Crawl next page (loop to 3)
2. Merge existing moves into crawled geokret
2. Load .csv move file
2. Merge .csv move coordinates into crawled geokret
2. Insert or Replace node in `full` database
2. Update current date into `basic` database
2. Update missing into `basic` database
2. Save current timestamp into `pending` database
2. Remove `gkid` from `pending` database


