[Purpose](#purpose)

[Overview](#overview)

[Housekeeping](#housekeeping)

[Security](#secuirty)

[Async mode](#async-mode)

[Core API calls](#core-api-calls)

[Error handling and retry strategy](#error-handling-and-retry-strategy)

[Example API flow](#example-api-flow)

# Purpose

This document describes Cronkite - a TAS-hosted service that can be used by apps to handle the heavy lifting of consuming a specific non-SoT API on all of the tenant's currently installed apps that produce that API.

If you are interested in using Cronkite in your app, please contact TAS and provide the following:

your app's name
your app's secret key

# Overview

As an example, in a replication scenario, the replication primary app (an ATS, say) needs to call POST /jobs/{jobID}/deltaPings on all of the replication secondaries to alert them when a new job is created.

With Cronkite, the ATS does not make these calls itself, but instead hands the work off to Cronkite via REST call (this is not a TAS API call):

````
POST https://cronkite.talentappstore.com/api/v1/apps/{app}/tenants/acme/broadcasts
Auth: hmac (using your app's secret key)
Request:
{
  "method": "POST",
  "apiDeveloper": "tas",
  "apiUriTemplate": "/m/candidates/{candidateID}/deltaPings", 
  "uri": "/m/candidates/10234/deltaPings", 
  "async": true,
  "requestBody": {
    "operation": "insert"
  }
}
````

Assuming that tenant acme had installed two apps that produced the API /m/candidates/{candidateID}/deltaPings, this would result in each receiving an incoming tenant API call like this (in this case the app jobboard):

````
POST acme.jobboard.com/api/v1//m/candidates/10234/deltaPings
Auth: hmac
Request:
{
    "operation": "insert"
}
````

Cronkite does not always broadcast blindly, but also obeys the {consumer} and {producer} conventions, returning an http error to the consumer in the case of {consumer} errors and only broadcasting to the correct producer in the case of {producer}.

# Housekeeping

# Security

Once Cronkite is set up to know about your app, it holds your app's secret key. This is used to authenticate your calls in to the Cronkite APIs, and also to make TAS core API calls on your app's behalf.

If your app's secret key changes, you need to contact TAS to have Cronkite updated.

# Async mode

The async flag indicates that the broadcast service should return immediately, rather than blocking until all of the calls to the individual API producers are complete. When async is true, the consumer (ATS in this case) is never informed of errors.

# Core API calls

Your app needs to propagate incoming core API calls from TAS to Cronkite, so that Cronkite can maintain its internal route queues. Specifically:

when your app is started (for a tenant), Cronkite drops any of its route queues that lead to a producer that is no longer installed
when your app is uninstalled (for a tenant), Cronkite drops all route queues for your app (i.e., the consumer)
Your app should propagate the 4 TAS core outgoing (i.e., incoming to your app) API calls to the corresponding Cronkite APIs, e.g.:

````
.. when your app receives POST /tenants/acme

POST https://cronkite.talentappstore.com/api/v1/apps/{app}/tenants/acme
Auth: hmac (using your app's secret key)
````
 
````
.. when your app receives DELETE /tenants/acme

DELETE https://cronkite.talentappstore.com/api/v1/apps/{app}/tenants/acme
Auth: hmac (using your app's secret key)
````

````
.. when your app receives POST /tenants/acme/starts

POST https://cronkite.talentappstore.com/api/v1/apps/{app}/tenants/acme/starts
Auth: hmac (using your app's secret key)
 ````

````
.. when your app receives POST /tenants/acme/halts

POST https://cronkite.talentappstore.com/api/v1/apps/{app}/tenants/acme/halts
Auth: hmac (using your app's secret key)
````
 
# Error handling and retry strategy

**TBD**

# Example API flow

A sample flow is shown below:

![Cronkite Diagram](https://github.com/talentappstore/tas-tenant-apis/blob/master/docs/doc/images/Cronkite.png)