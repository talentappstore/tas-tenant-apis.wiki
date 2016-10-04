[Conventions](#conventions)

[Replication convention](#replication-convention)

* [Features](#features)

* [Overview](#overview)

* [Example API flow](#example-api-flow)

* [APIs required for replication](#apis-required-for-replication)

* [Primary key properties](#primary-key-properties)

[Error handling in tenant APIs](#error-handling-in-tenant-apis)

* [http status codes](#http-status-codes)

* [application/problem+json responses](#applicationproblemjson-responses)

[Constant resource representation in tenant APIs](#constant-resource-representation-in-tenant-apis)

* [Exception](#exception)

[Tenant-specific web resources](#tenant-specific-web-resources)

[URLs for complex resources](#urls-for-complex-resources)

[SSO conventions](#sso-conventions)

* [Add the isSignedIn parameter to outgoing links](#add-the-issignedin-parameter-to-outgoing-links)

* [Add a filter to handle the isSignedIn parameter on incoming traffic](#add-a-filter-to-handle-the-issignedin-parameter-on-incoming-traffic)

* [Tracker session behaviour](#track-session-behaviour)

* [Secure redirect](#secure-redirect)

* [Patterns](#patterns)

[Correlation ID in tenant APIs](#correlation-id-in-tenant-apis)

[/{ct}/{ca} (consumer) and /{pt}/{pa} (producer) segments](#ctca-consumer-and-ptpa-producer-segments)

* [Examples](#examples)

# Conventions

Conventions are patterns or practices that we follow at TAS when defining APIs and developing apps.

The TAS core itself knows nothing about conventions, so when building apps you can follow these conventions or not as suits you.

# Replication convention

Replication is a convention/pattern that allows one or more **replication secondary** apps to maintain a real-time copy of the master data held on a single **replication primary** app.

For example:

the replication primary app might be an ATS that produces an API like **GET /jobs**
the replication secondary app might be a job board that wants to maintain its own local database of jobs, kept in synch with the jobs held on the ATS
You shouldn't use replication unless you need to. In the example above, the job board might be able to simply call **GET /jobs** each time a candidate visited the site. However sometimes replication is required.

The TAS core itself is unaware of the concept of replication. Replication is simply tenant API calls between apps as far as TAS is concerned. Your app can approach replication in any way it wants - there is no need for it to follow this pattern. However if it does, your app will be more likely to interoperate with other apps.

## Features

The replication pattern described here:

* Is real-time (non-polling)
* Supports partial replication - the secondary can choose to maintain a subset of the instances of the master records (e.g., only jobs that are currently open) or a subset of the properties on the instances (e.g. only the job's title, and not its description or attached documents).
* Relies on a bulk load phase, where immediately after install, the secondary gradually loads up all of the master data that already exists at the primary. The pattern is best suited to a single-threaded implementation.

## Overview

Following the standard replication pattern, the ATS and job board apps in the example above would work together as below:

* A tenant has already installed the ATS app (the primary)
* The tenant installs the job board app (the secondary)
* The job board app starts its bulk loading phase
* The job board repeatedly calls GET /jobs/{} until it has loaded all of the existing jobs from the ATS
* Since the bulk load phase might take hours, or days, the job board keeps track of the most recently loaded job in a persistent store (such as the repstate app), so that it can pick up and continue the bulk load phase if the tenant is disrupted, or the app itself is restarted
* Eventually the job board's bulk load phase is complete
* The job board now listens for incoming alerts about changes to the master set of jobs
* At some point, a new job is created inside the ATS
* The ATS sends a "ping" to the job board to alert it of the new data
* Unless the ping is for a delete, the job board calls GET /jobs/{} to fetch the new/updated data, and updates its local database

## Example API flow

Below is a detailed message sequence diagram showing the API flows between replication primary and secondary and TAS.

In this example, the replication primary is an ATS holding the master set of candidates, and the replication secondary is a new candidate search app called "ferret".

This example also shows the use of the repstate app, which acts as a persistent store for the secondary's state during the bulk load phase.

![Conventions Diagram](https://github.com/talentappstore/tas-tenant-apis/blob/master/docs/doc/images/Conventions.png)

## APIs required for replication

As seen above, for a given types of master data (e.g. jobs), replication requires the following APIs:

* Produced by the primary and consumed by the secondary
 * Get a master record by its "primary key", e.g. **GET /jobs/{jobID}**
 * Get the master record with the first/lowest primary key value, e.g. **GET /jobs?$orderby=id&$top=1**
 * Get the master record with the next primary key value, e.g.: **GET /jobs?$filter=id gt 100&$orderby=id&$top=1**
* Produced by the secondary and consumed by the primary
* Alert secondaries of a change to a master record, e.g. **POST /jobs/{jobID}/deltaPings**.
 * (The primary must queue pings in the event of any secondary being unavailable, until it becomes available again - it might use something like a broadcast service to achieve this).

## Primary key properties

The primary key used by the primary must:
* be immutable
* be of either integer or aphanumeric type
* use consistent sorting [specify], so that the secondary can do key comparisons client-side

# Error handling in tenant APIs

## http status codes

Where possible, when indicating errors, API producers should document and use existing, meaningful http error codes.

For example, **409 Conflict** could be returned if a consumer tried to create object "foo" but such object already exists.

If there is no suitable code, APIs should just use 400 or 500 as appropriate - we don't currently define new http status codes.

The RAML for the API should document the superset of http status codes that an API may produce - no app producing the API should return any other statuses.

## application/problem+json responses

In addition to the status code, APIs responding with errors (other than self-explanatory ones such as 404) should also return a body of type application/problem+json as per Problem Details for HTTP APIs.

The application/problem+json format uses the "type" field (a URI) to identify the type of error.

For predictable error cases (e.g. create a job application fails because the job is closed), the API documentation should specify actual values for type. At TAS, we start our types with http://constants.talentappstore.com/httpProblems/. For example:

````
/applications:
  post:
    responses:
      200:
      500:
        body:
          application/problem+json:
            schema: !include ../schemas/applicationProblem.json
            description: |
              The app producing the API should return one of the following values in the type field where appropriate:
              - http://constants.talentappstore.com/httpProblems/jobClosed - the job is closed 
              - http://constants.talentappstore.com/httpproblems/tooLate - its after midnight 
````

Apps may also throw errors with undocumented values for type (obviously the consumer won't be able to take any specific action in this case).

# Constant resource representation in tenant APIs

By convention in TAS's tenant APIs, resource representations are consistent (for a given media type).

That is, an API call like GET /positionOpenings (for example) returns the same data to all callers, regardless of the consuming app (or of the principal in the case of OAuth APIs).

This does not imply that all callers can always access the resource - in OAuth in particular, some principals might receive 403 errors depending on business rules. However if a caller can access the resource, they will see the same data as any other caller.

This convention helps with scaling by allowing caching *behind* the authorisation layers in a layered architecture, for example:

````
API consumer calls GET /positionOpenings/10334
   -> (internet)
      -> SSL offload
         -> auth
            -> business rules checking (e.g. can this principal access this resource?)
               -> cache/ reverse proxy (resource representations are constant, hence can often be cached)
                  -> origin API server (if not in cache)
````

## Exception

The exception that proves the rule is when an API ends in "/me". The responses of such API calls should not be cached.

# Tenant-specific web resources

Its useful for apps to keep tenant-specific (i.e. not base domain) resources under "/t". That way the app can apply blanket handling of the tazzy-tenant header and refuse any requests without it.

# URLs for complex resources

We try and follow something like this pattern for urls of complex resources.

Class - broad family for the resource, e.g. buttons
Who - principal type who can view the resource + actual viewer, e.g., me, anonymous, byID/{id}
Where - significant location, e.g. general, /jobs/{job} - possibly implied by who  
What - specific resource type, e.g. possibles, meta, omitted where obvious
Which - further filtering (over location), e.g. byName/{name}, byApp

e.g.: /items/toCandidate/me/jobs/{job}/itemMetas/byName/{item}

Class - /items
Who - /toCandidate/me
Where - /jobs/{job}
What - /itemMetas
Which - /byName/{item}

# SSO conventions

This section has some conventions that most apps that use SSO should follow.

## Add the isSignedIn parameter to outgoing links

Some apps have pages that work both when the user is signed in, and when they are not.

For example a career site may have a job landing page like:

````
https://acme.careersiteapp.com/jobs/100
````
When the user **is not** signed in, the page displays an apply button.

When the user **is** signed in, the apply button changes to "You've already applied". The page also detects that they are an employee, and a "refer a friend" button appears.

A problem occurs when the user follows a link from one app, where they are signed in, to another app, where they are not signed in (but could be instantly thanks to SSO). For example:

* The candidate surfs to the careers site, then into a specific job, then clicks apply. They are redirected to the apply app.
* They authenticate and apply.
* Finally they click back to the careers site app. The career site app does not know that they are signed in, so it cannot display its contents intelligently (e.g., displaying "you've already applied" instead of an apply button).
One solution to the above would be for the career site to always ask everyone to log in before viewing the page, but that would be a barrier for non-signed in users, and cause SEO problems.

So to handle this we follow this convention:

_Whenever an app emits a link which it believes is to another app, and there is a signed in user, it appends the "isSignedIn" hint to it._

The hint indicates to the destination app that the user is most likely already signed in, so it is probably OK to ask them to authenticate since we have good reason to believe the process will be instant and invisible (thanks to SSO).
In the example above, when the apply app links the user back to the job on the career site via acme.careersiteapp.com/jobs/100, it appends the isSignedIn hint as follows:

````
https://acme.careersiteapp.com/jobs/100?isSignedIn=candidate
````

## Add a filter to handle the isSignedIn parameter on incoming traffic


Apps that use SSSO should incorporates a isSignedIn filter, which behaves as follows:

````
for all requests with the isSignedIn query parameter
   if the parameter's value == the principal type for this app
      // the user is likely signed in
      force the user to authenticate before visiting the page (with the isSignedIn parameter stripped off)
````

## Tracker session behaviour

## Secure redirect

/t/secure/redirect?redirectPage={uri}

NOT KNOWN THAT THIS IS NEEDED OR DESIRABLE. A redirect (http 302) hidden behind SSO. users arriving here must log in, then are immediately redirected to redirectPage. The redirect uri must start with "/", i.e. not be absolute - this prevents an attack where someone puts their own dodgy "enter your credit card details" page behind your app's login to make it look legit. Apps that allow user generated content (e.g. allow someone to host their dodgy pages on the app) should probably not have this resource.

## Patterns

SSO-enabled apps might want to use some of the following patterns for their pages:
````
**Login required?**	**Implementation details**
**Never	**         White-listed in the proxy's SSO settings

**Always**         Not white-listed in the proxy's SSO settings

**loggedIn aware** All pages are typically subject to the loggedInFilter described above

**Conditional**    _e.g. job details page requires login if the job is only visible to internals, so we can see if candidate is internal: _

(inside rendering code)
if [something indicates that] login required
	if tazzy-saml request header is not present
		redirect to /t/secure/redirect?redirectPage=
		  {current page URL, urlencoded}
.. else ..		
render normally	
	
**Conditional, but fail if not logged in** _Resources that may require login but don't redirect to SSO, e.g. small buttons intended for rendering inside iframes that don't provide enough room for the IdP disco panel and just display as gray if candidate not logged in. _

(inside rendering code)
if [something indicates that] login required
	if tazzy-saml request header is not present
		render as gray
.. else ..		
render normally	
	
**Embedded login**   _Resources that render with or without login, but embed the login panel (IdP discovery service) if not logged in. e.g. a job application form that displays but with fields grayed out if candidate is not logged in. _
````

(inside rendering code)
if tazzy-saml request header is not present
   embed an iframe with src=/t/secure/redirect?redirectPage=
      {current page}
   when the iframe is logged in it redirects the top level window  
else
   don't embed the iframe   

# Correlation ID in tenant APIs

To quote from :

Correlation ids are essentially an id that is generated and associated with a single (typically user-driven) request into the application that is passed down through the stack and onto dependent services. In SOA or microservice platforms this type of id is very useful, as requests into the application typically are ‘fanned out’ or handled by multiple downstream services, and a correlation id allows all of the downstream requests (from the initial point of request) to be correlated or grouped based on the id. So called ‘distributed tracing’ can then be performed using the correlation ids by combining all the downstream service logs and matching the required id to see the trace of the request throughout your entire application stack (which is very easy if you are using a centralised logging framework such as logstash).

Use the same "X-Request-ID" request header used by Heroku, RoR and others.

# /{ct}/{ca} (consumer) and /{pt}/{pa} (producer) segments

**This needs work! Ignore for now.**

Using /{ct}/{ca} (consumer) and /{pt}/{pa} (producer) segments within a tenant API's URI template is a signal to any app producing or consuming the API that to be valid, API calls should have the (consumer) == the actual consumer, and (producer) == the actual producer.

This means a tenant can install an app like a job board that consumes (say) the API **/jobs/byConsumer/{ct}/{ca}**, confident that (as long as either (a) the consumer app obeys the convention, and/or (b) the producer enforces it) the job board will only ever access its own postings, and not the posting for some other job board.

## Examples

Given that the app "zambo", from the developer "zamsoft":

````
- consumes /jobs/{ct}/{ca}
- produces /jobs/{pt}/{pa}/deltaPings
````
...the convention means that, when installed by the tenant acme, zambo (and only zambo):

````
- can consume		GET /jobs/acme/zamsoft/zambo
- can produce		POST /jobs/acme/zamsoft/zambo/deltaPings
````
.. and that zambo:

````
- can not consume	GET /jobs/acme/zamsoft/fruitbat
- will never produce	POST /jobs/acme/zamsoft/fruitbat/deltaPings
````
In another example, the repstate app provides a centralised store where apps that act as replication secondaries can store the position of where they are up to in the bulk load phase of replication. Other apps can look in and summarise the readiness of all of the replication secondaries the tenant has installed.

Assuming the replicator cursor app:

````
- produces /replicationStatuses/{ct}/{cad}/{ca}/{apiDev}/{apiURI}
````
...then, when installed by the tenant acme, zambo (and only zambo):

````
- can consume		POST /replicationStatuses/acme/zamsoft/zambo/tas/requisitions
- can consume		GET /replicationStatuses/acme/zamsoft/zambo/tas/requisitions
.. and zambo:
````

````
- can not consume	POST /replicationStatuses/acme/zamsoft/fruitbat/tas/requisitions
- can not consume	GET /replicationStatuses/acme/zamsoft/fruitbat/tas/requisitions
````
**NOTE**: this approach causes tighter coupling since the producer is changing its behaviour depending on who the consumer is. That implies the tenant can't just rip and replace the consumer (just as they can't once the consumer contains its own state).