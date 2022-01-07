# Configuration Options for config.ini
Below are the list of options available in config.ini

## Location
`./config.ini`

## Sample
`./setup/config.ini.sample`

Copy and rename the sample to the root folder or a default config will be created on first launch

## Plex.tv
|Key|Type|Default|Description|
|---|---|---|---|
|username|`str`||Plex.tv username|
|password|`str`||Plex.tv password (do not need to specify if including a token)|
|token|`str`||[Plex.tv token](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/) (do not need to specify if including a password)|
|servername|`str`||Plex server name|

## Server
Only needs to be set if not using Plex.tv credentials, may still need token depending on your security configuration
|Key|Type|Default|Description|
|---|---|---|---|
|address|`str`||Address to your server, either URL or IP address without preceding protocol|
|ssl|`bool`|True|Use SSL|
|port|`int`|32400|Plex server port|

## Security
|Key|Type|Default|Description|
|---|---|---|---|
|ignore-certs|`bool`|False|Option to ignore SSL certifications, should be used only for testing|

## Offsets
Adjustable offsets to calibrate the autoskip feature
|Key|Type|Default|Description|
|---|---|---|---|
|start|`int`|2000|Offset start time in milliseconds|
|end|`int`|1000|Offset end time in milliseconds|

## Allowed
[Where to find ratingKeys](https://github.com/mdhiggins/PlexAutoSkip/wiki/ratingKeys)

Leave all options blank to allow all. Setting any of the allowed parameters will block all content not on the lists
|Key|Type|Default|Description|
|---|---|---|---|
|keys|`csv`||List of ratingKeys allowed to use the autoskip feature|
|seasons|`csv`||List of parentRatingKeys (for seasons) allowed to use the autoskip feature|
|shows|`csv`||List of grandparentRatingKeys (for shows) allowed to use the autoskip feature|

## Blocked
[Where to find ratingKeys](https://github.com/mdhiggins/PlexAutoSkip/wiki/ratingKeys)
|Key|Type|Default|Description|
|---|---|---|---|
|keys|`csv`||List of ratingKeys blocked from using the autoskip feature|
|seasons|`csv`||List of parentRatingKeys (for seasons) blocked from using the autoskip feature|
|shows|`csv`||List of grandparentRatingKeys (for shows) blocked from using the autoskip feature|

