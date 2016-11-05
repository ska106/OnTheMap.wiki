## What is Parse?
[Parse](http://parse.com/) is a common solution used by mobile apps for persisting data in the cloud, and it is one of many alternatives to using Core Data. For "On the Map", you will be required to interact with the Parse API to access data about pin locations and links in the cloud.

### Parse Closing its Service
`On January 28, 2017, Parse will be shutting down its service. The full announcement can be found at Parse Blog: Moving On. But, don't worry! "On the Map" can still be completed without any large scale changes because we have self-hosted our own Parse server.`

`The only change required is that you must update the base URL for all endpoints used in your networking code:`

`https://api.parse.com/1/classes becomes https://parse.udacity.com/parse/classes`

## Getting Started with Parse
Parse, like many other API’s, treats data as objects. These objects are very similar to objects in Swift. For “On the Map”, you will be working with __StudentLocation__ objects.

But, before you can use Parse, you will need to know our Parse Application ID and REST API Key for “On the Map”:

__Parse Application ID__: QrX47CA9cyuGewLdsL7o5Eb8iug6Em8ye0dnAbIr

__REST API Key__: QuWThTdiRmTux3YaDseUSEpUKo7aBYM737yKd4gY

You will be required to specify the Parse Application ID and REST API Key for all requests to the Parse API. Since everyone will be using the same Parse Application ID and REST API Key, the data on Parse could be overwritten and changed at anytime. For a production-quality app this would be very bad, but since this is app is just for learning purposes, don’t sweat it!