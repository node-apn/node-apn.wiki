# node-apn community wiki

node-apn is a Node.js module for interfacing with the Apple Push Notification service.

## Features

- Fast
- Maintains a connection to the server to maximise notification batching and throughput.
- Enhanced binary interface support, with error handling
- Automatically sends unsent notifications if an error occurs
- Feedback service support
- Complies with all best practises laid out by Apple

## Installation

Via [npm][]:

	$ npm install apn

## Quick Start

A [[Quick Start]] introduction to using node-apn.

## Preparing Certificates

[[Preparing Certificates]] gives information on converting the certificate provided by Apple, and your private key into the correct format for node-apn to use

## Users

Join the [node-apn Google group][googlegroup] to talk about the module including problems and ideas you may have.

* [[Projects, Applications, and Companies Using node-apn]]

## Resources

* [Local and Push Notification Programming Guide: Apple Push Notification Service][pl]
* [Apple Technical Note: Troubleshooting Push Notifications][tn2265]

[pl]: https://developer.apple.com/library/ios/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/Chapters/ApplePushService.html#//apple_ref/doc/uid/TP40008194-CH100-SW1 "Local and Push Notification Programming Guide: Apple Push Notification Service"
[tn2265]: http://developer.apple.com/library/ios/#technotes/tn2265/_index.html "Troubleshooting Push Notifications"
[googlegroup]:https://groups.google.com/group/node-apn "node-apn Google Group"

[npm]: https://npmjs.org