# [SSH](https://github.com/charonn0/RB-libssh2/wiki/SSH).[Session](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session).SetLocalBanner

## Method Signature
```realbasic
 Sub SetLocalBanner(BannerText As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`BannerText`|String|The local banner text to set.|

## Remarks
Before calling [Connect()](https://github.com/charonn0/RB-libssh2/wiki/SSH.Session.Connect), you may call this method to set the local welcome banner.
