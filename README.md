# ibrahimmohammednaji2-bot.github.io

The home page sends you to [Zombie Attack](https://ibrahimmohammednaji2-bot.github.io/outbreak-zombie-shooter/).

`.well-known/assetlinks.json` is what lets the Zombie Attack Android app (the
Google Play version) open the game full screen: it names the app and the
fingerprints of the keys it is signed with. Once the app is on Google Play,
the fingerprint of Google's own app signing key (Play Console → Test and
release → App integrity) has to be added to the list as well.

`.nojekyll` stops GitHub Pages from hiding the `.well-known` folder.
