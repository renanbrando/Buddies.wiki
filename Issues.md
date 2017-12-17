# Common Issues

## Problem with Android Platform
If any error show up regarding android platforms you might consider add the platform in the following version:

`ionic cordova platform update android@6.3.0`

If the error persistis use the following commands:

`cordova plugin rm cordova-plugin-compat --force`

`cordova plugin add cordova-plugin-compat@1.2`

`cordova platform rm android`

`cordova platform add android@6.3.0`

`npm install android-versions --save`
