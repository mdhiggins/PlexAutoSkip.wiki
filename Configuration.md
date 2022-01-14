# Configuration Options for config.ini
Below are the list of options available in config.ini

## Location
`./config/config.ini`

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

_If you're using 2FA for your Plex.tv account, leave the password blank and use a token for authentication_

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

# Configuration Options for custom.json
Below are the list of options available in custom.json

## Location
`./config/custom.json`

## Sample
`./setup/custom.json.sample`

## markers
[Where to find ratingKeys](https://github.com/mdhiggins/PlexAutoSkip/wiki/ratingKeys)

Set you main key as your ratingKey for the content (parentRatingKey or grandparentRatingKey can be used as well), followd by an array containing dicts with the following 2 parameters

|Key|Type|Default|Description|
|---|---|---|---|
|start|`int`||Start time of skip in milliseconds|
|end|`int`||End time of skip in milliseconds (where it will seek to)|

## allowed
[Where to find ratingKeys](https://github.com/mdhiggins/PlexAutoSkip/wiki/ratingKeys)

Leave all options blank to allow all. Setting any of the allowed parameters will block all content/users not on the lists
|Key|Type|Default|Description|
|---|---|---|---|
|users|`array`||List of plex.tv usernames allowed to use the autoskip feature|
|keys|`array`||List of ratingKeys allowed to use the autoskip feature|
|seasons|`array`||List of parentRatingKeys (for seasons) allowed to use the autoskip feature|
|shows|`array`||List of grandparentRatingKeys (for shows) allowed to use the autoskip feature|

## blocked
[Where to find ratingKeys](https://github.com/mdhiggins/PlexAutoSkip/wiki/ratingKeys)
|Key|Type|Default|Description|
|---|---|---|---|
|users|`array`||List of plex.tv usernames blocked from using the autoskip feature|
|keys|`array`||List of ratingKeys blocked from using the autoskip feature|
|seasons|`array`||List of parentRatingKeys (for seasons) blocked from using the autoskip feature|
|shows|`array`||List of grandparentRatingKeys (for shows) blocked from using the autoskip feature|

