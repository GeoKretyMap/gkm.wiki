The xml documents available at api.geokretymap.org are available in multiple kind of formats.

# Basic informations

* https://api.geokretymap.org/gk/{$gkid}

## Example output:
```
<gkxml version="1.0" date="2016-05-11T19:26:15.343Z">
  <geokrety>
    <geokret id="57383" missing="1" date="2016-05-11" dist="0" lat="52.48167" lon="20.90650" waypoint="OP8FWW" owner_id="32841" state="0" type="0" last_pos_id="918847" last_log_id="918847" image="1462822923fe7zm.jpg">Kocham Cypr</geokret>
  </geokrety>
</gkxml>
```

# Full informations

* https://api.geokretymap.org/gk/{$gkid}/details

## Example output:
```
<gkxml version="1.0" date="2016-05-09T21:42:27.719Z">
  <geokrety>
    <geokret id="57383">
      <name><![CDATA[Kocham Cypr]]></name>
      <description><![CDATA[Miejsce jedno z najbardziej ulubionych przez moją żonę i wspólniczkę w geocachingu.Załączony przedmiot to pamiątka z wyspy Afrodyty nazywany okiem cyklopa. Niech pokona conajmniej odległość z Warszawy do Larnaki i z powrotem.]]></description>
      <owner id="32841"><![CDATA[szpakul]]></owner>
      <datecreated/>
      <distancetravelled dist="0"/>
      <places>1</places>
      <state>0</state>
      <missing>0</missing>
      <position latitude="52.48167" longitude="20.90650"/>
      <waypoints>
        <waypoint id="918847"><![CDATA[OP8FWW]]></waypoint>
      </waypoints>
      <type id="0">Traditional</type>
      <image title="Oko Cyklopa">1462822923fe7zm.jpg</image>
      <moves last_id="918847">
        <move>
          <id>918847</id>
          <position latitude="52.48167" longitude="20.90650"/>
          <wpt alt="pl">OP8FWW</wpt>
          <date moved="2016-05-09 23:00"/>
          <user id="32841"><![CDATA[szpakul]]></user>
          <application using=""/>
          <comment/>
          <logtype id="0">Dropped to</logtype>
          <distancetravelled unit="km">0</distancetravelled>
        </move>
      </moves>
    </geokret>
  </geokrety>
</gkxml>
```

