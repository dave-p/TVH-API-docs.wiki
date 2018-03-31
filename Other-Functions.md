This section describes other functions which can be accessed via HTTP. They are not part of the HTTP API and so are not preceded by 'api'.

Unless otherwise stated no special privilege is needed to use these functions.

## dvrfile

## imagecache

## markdown

## play

## playlist/\<format\>/\<source\>/\<filter type\>/\<filter value\>
This is a complex function which outputs lists of content available from the server, in various formats and filtered in several ways.
### playlist format
The value of \<format\> in the URL specifies the format of the output. The options are:

`e2`

`m3u`

`m3u8`

`satip`

If the format is omitted then m3u is assumed.
### playlist source
The value of \<source\> specifies the type of information to be supplied. The options are:

`channels`

`recordings`

`tags`
### playlist filter
The values of \<filter type\> and \<filter value\> allow the output to be filtered. The options are:

`channelid`

`channelnumber`

`channelname`

`channel`

`tagid`

`tagname`

`tag`

`dvrid`
```
$ curl  http://192.168.0.1:9981/playlist/channels

#EXTINF:-1 tvg-id="90a325df8d683eb014cf0abf56943e8d" tvg-chno="1005",CNN
http://192.168.0.1:9981/stream/channelid/1596302224?ticket=8849d82e41bf5ba9661a7077d70616450fce5239&profile=pass
#EXTINF:-1 tvg-id="c44d3390a7b5ecb59a074fff73a6b532" tvg-chno="2000",BBC R4 FM
http://192.168.0.1:9981/stream/channelid/271797700?ticket=1378d6c1e96c330dd0c758daf3feb906c078b099&profile=pass
```
The `ticket` parameter is part of the TVHeadend authentication system; it is only valid for 5 minutes and should be removed from the URL. This will force the server to re-authenticate the request.
## playlist/satip/channels
Outputs a list of channels potentially available from the SAT>IP server. This list is output even if the SAT>IP server is disabled (by setting its RTSP port to 0).

The output is identical to `playlist/channels` except that the 'ticket' parameter is omitted.
## state
Outputs the TVHeadend version number and a (text) list of channels. This function requires Admin privilege.

The binary hash is only filled-in if the server runs on an x86 processor.
```
$ curl  'http://user:pass@192.168.0.1:9981/state'

Tvheadend 4.3-1215~g5782d8c14-dirty  Binary SHA1: 0000000000000000000000000000000000000000

Channels
----------------------------------------------
tru TV (13183175)
  refcount = 0
  number = 156
  icon = <none set>

ITV3 (54665543)
  refcount = 0
  number = 114
  icon = <none set>
...
```
## stream
## xmltv/xxx/yyy
Outputs the EPG in XML format. The value of 'xxx' is used to filter the output and may be one of the following:

`channelid` - 'yyy' is the channel id, given as part of the URL in `playlist/channels`

`channelnumber` - 'yyy' is the LCN of the channel

`channelname` - 'yyy' is the name of the channel (exact, case-sensitive match)

`channel` - 'yyy' is the uuid of the channel

`tagid` - 'yyy' is the tag id

`tagname` - 'yyy' is the name of the tag (exact, case-sensitive match)

`tag` - 'yyy' is the uuid of the tag

`channels` - List the entire EPG; 'yyy' is not used.
```
$ curl  http://192.168.0.1:9981/xmltv/channels

<programme start="20180406230000 +0100" stop="20180406233000 +0100" channel="52d1287e4ee8b546e191db94684434a2">
  <title lang="eng">ITV News at Ten</title>
  <desc lang="eng">ITV News at Ten provides a fresh perspective on the major stories of the day with national and international news with reports and analysis from ITV&apos;s Correspondents. [S]</desc>
</programme>
...
```
