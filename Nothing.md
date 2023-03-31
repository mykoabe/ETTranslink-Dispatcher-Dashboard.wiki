Please continue to update and improve this page. 
## Navigating Google Analytics

Welcome to the world of Google Analytics! In this guide, we'll walk you through the basics of how to navigate and use this powerful tool in the codebase.
The codebase uses Universal Analytics (UA).


### Getting Started

First things first, There is a google analytics account for this app so you'll need to access your Google Analytics account. If you haven't already, the team lead can help you get set up.  Once you have access, you can sign in and start exploring!

Note: Google Analytics permissions can be given per account or per property.


***
### Distributor Analytics Overview
For each distributer different google analytics accounts are created. 
![image](https://user-images.githubusercontent.com/57587084/229089476-91eef5e3-c946-477c-b44c-c00eda21a4f0.png)


#### LineupApp 
For LineupApp distributer, a Google Analytics account named 'LineupApp - Web' was created. This account contains 3 Google Analytics properties:

1. LineupApp - Web - Dev UA-187652104-1
2. LineupApp - Web - QA UA-187652104-2
3. LineupApp - Web - Production UA-187652104-3

#### PagerTec
For PagerTec distributer, a Google Analytics account named 'FusionWeb' was created. This account contains 3 Google Analytics properties:

1. FusionWebDev UA-184062150-1
2. FusionWebQA UA-184062150-3
3. FusionWebProd UA-184062150-4


***
### Google Analytics Views Overview
Each property has the following report views.

1. Real-Time View - Monitor current visitor behavior and interactions on your site.
2. Audience View - Gain insights into demographic, geographic, and interest-based characteristics of the site's visitors.
3. Acquisition View - Analyze how users find the site, including which channels and campaigns drive traffic.
4. Behavior View - Analyze visitor interactions with the site, including popular pages and paths through the site.
5. Conversion View - Track and analyze visitor actions on the site, such as purchases or form submissions.
 
### Configuring Event Tracking

> To look the configured events go to Behavior > Events 

> Google Tag manager IDs are needed to add events.
`1. lineupappProd - 'GTM-K5ZJZ3C'
  --- TODO --- get GTM IDs for other distributers also
`
> To add new events to the GA the codebase uses two modules.
   1. [react-ga](https://www.npmjs.com/package/react-ga) - This is a JavaScript module that used to include Google Analytics tracking code in the app.
   2. [react-gtm-module](https://www.npmjs.com/package/react-gtm-module) - This is a Javascript module is used to implement Google Tag Manager.

   How this is configured in the app.
   The GTM module is initialized in DeviceInfo.js.
   https://github.com/benyehooda/LineupApp/blob/master/WebApp/src/Stores/DeviceInfo.js#:~:text=const%20googleAnalyticsTrackId%20%3D,tagManagerArgs)%3B
   

   

  
 


























