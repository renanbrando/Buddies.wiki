# Welcome to the Buddies wiki!

## To install the project:
`git clone <repository>`

`cd <repository>`

`npm install`

## To run the project:

### Android

`ionic cordova platform add android`

`ionic cordova build android`

`ionic cordova run android`

### iOS

`ionic cordova platform add iOS`

`ionic cordova build iOS`

`ionic cordova run iOS`

## Add pet via NFC or QR Code
In order to import a pet you must write its properties in the following format:

petname|petgender|petbirthday|petspecie|petrace|petcolor|petheight|petweight

Either in a QR Code or NFC tag this must be a string with **all** attributes from the animal,
after that the app will do trick in order to import it to your logged user.

## QR Code sample to import
![QR Code Pet](http://api.qrserver.com/v1/create-qr-code/?color=000000&amp;bgcolor=FFFFFF&amp;data=QRCodePet%7Cm%7C2017-02-02%7CQRCode%7Cqrcode%7Cwhite%7C1%7C1&amp;qzone=1&amp;margin=0&amp;size=400x400&amp;ecc=L)

## Sample text to add in QR Code or NFC tag

Buddy|m|2010-02-02|Dog|Golden Retriever|Yellow|2|8