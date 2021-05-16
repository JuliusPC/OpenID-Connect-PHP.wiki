Since jumbojett seems not be able or willing to fix problems with [jumbojett/OpenID-Connect-PHP](https://github.com/jumbojett/OpenID-Connect-PHP) anymore, I forked the repo and fixed some issues. Below table shows the progress on some issues:

| Issue (or PR) | resolved in this repo | resolved in upstream repo? | comment |
| --- | ---- | --- | --- |
| [174](https://github.com/jumbojett/OpenID-Connect-PHP/issues/174) | ✓ | | added `httpUpgradeInsecureRequests()` for this |
| [255](https://github.com/jumbojett/OpenID-Connect-PHP/issues/255) and [PR 251](https://github.com/jumbojett/OpenID-Connect-PHP/pull/251) | ✓ | | |
| [PR 178](https://github.com/jumbojett/OpenID-Connect-PHP/pull/178) and [PR 127](https://github.com/jumbojett/OpenID-Connect-PHP/pull/127) | ✓ | | |
| [PR 179](https://github.com/jumbojett/OpenID-Connect-PHP/pull/179) | ✓ | | |
| [206](https://github.com/jumbojett/OpenID-Connect-PHP/issues/206) and [PR 245](https://github.com/jumbojett/OpenID-Connect-PHP/pull/245), [PR 215](https://github.com/jumbojett/OpenID-Connect-PHP/pull/215) | ✓ | | As of 1.1.2, the algorithm to determine if `client_secret_basic` or `client_secret_post` will be used for authentication in `refreshToken()` and `requestClientCredentialsToken()` is now the same like in `requestTokens()`. |
| [169](https://github.com/jumbojett/OpenID-Connect-PHP/issues/169) | | | |
| [120](https://github.com/jumbojett/OpenID-Connect-PHP/issues/120) | | | |
| [194](https://github.com/jumbojett/OpenID-Connect-PHP/issues/194) and [PR 195](https://github.com/jumbojett/OpenID-Connect-PHP/pull/195) | | | |
| [PR 225](https://github.com/jumbojett/OpenID-Connect-PHP/pull/225) | ✓ | | This needs to be checked against the spec, should the `openid` scope be added in every case? Regardless of the flow in which the refresh token was obtained in Authorization Code Grant with `openid` scope or Resource Owner Password Credentials Grant? **Rare edge case. Maybe the ROPCG should be removed from the library.** |
| [206](https://github.com/jumbojett/OpenID-Connect-PHP/issues/206) and [PR 245](https://github.com/jumbojett/OpenID-Connect-PHP/pull/245) | | | Check if this should be applied to every token request routine. |
| [163](https://github.com/jumbojett/OpenID-Connect-PHP/issues/163) | ✓ | | You can disable nonce checking if you really need via `setUnsafeDisableNonce(true)` |