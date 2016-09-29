Table of contents

[Table of contents](#table-of-contents)

[Overview](#overview)

[About engagements](#about-engagements)

[About engagement types](#about-engagement-apps)

[Related apps](#related-apps)

[Diagram](#diagram)

[Billing and financials](#billing-and-financials)

[Writing your app](#writing-your-app)

[Resources](#resources)

[Produce /tenants API](#produce-tenants-api)

[Dealing with unverified tenants](#dealing-with-unverified-tenants)

[Produce /engagementTypes API](#produce-engagementtypes-api)

[Consume /engagementTypes/deltaPings API](#consume-engagementtypesdeltapings-api)

[Produce /landingPage API](#produce-landingpage-api)

[Produce /engagements/byID/{}/tenantDeltaPings API](#produce-engagementsbyidtenantdeltapings-api)

[Consume GET /engagements/byID/{} API](#consume-get-engagementsbyid-api)

[Consume POST /engagements/byID/{}/appDetails API - underway](#consume-post-engagementsbyidappdetails-api---underway)

[Get candidate input](#get-candidate-input)

[Consume POST /engagements/byID/{}/appDetails API - complete](#consume-post-engagementsbyidappdetails-api---complete)

[Consume GET /candidates/me/homePage](#consume-get-candidatesmehomepage)

[Other scenarios](#other-scenarios)

[Recognising on hold](#recognising-on-hold)

[Fetching the view](#fetching-the-view)

[HR-XML](#hr-xml)

# Overview

This document is intended to help developers build engagement apps for Talent App Store.

## About engagements

An **engagement **is an interaction relating to the candidate for a job application that takes place at any point during the recruitment process, for example:

* undertaking a skills assessment
* carrying out reference checks
* cultural/fit analysis
* carrying out medical checks or drug tests
* capturing video interviews
* gamification interaction
* probity check
* HR-XML style assessment

The tenant (customer) typically uses the results of engagements to decide whether/how to proceed with the job application.

An engagement might involve input from:

* the candidate themselves, e.g. an online questionnaire where the candidate provides some data that can be used to calculate their cultural fit with the company they are apply for.
* a trusted third party, e.g. a fact checking firm that verifies that the details in a candidate's resume are accurate.
* a user inside the tenant, e.g. a recruiter providing some information.
* no-one, e.g. a fully automated computer program that scours social networks and web sites, scraping the online footprints of the candidate.
* some combination of the above.

## About engagement types

Once the tenant has installed an engagement app, the app must make a number of **engagement types** available to the tenant. Every engagement is of a single engagement type.

Engagement apps may produce:

* highly customised types, where each tenant has their own unique set of engagement types, tailored to their needs (e.g., "Acme finance graduate assessment").
* a single, universal engagement type that is the same for all tenants installing the app (e.g. "MS Word proficiency").
* some combination of the above.

A large organization may rely on tens or hundreds of different engagement types, from a variety of engagement apps, depending on the variety of roles on offer and their reliance on engagements rather than formal interviews or phone screens.

## Related apps

Performing an engagement is a cooperative effort between three apps that call APIs on each other:

1. Your engagement app. Your app does the hard word of actually conducting the engagement. For example a basic numeracy testing engagement might guide the candidate through a series of web pages, each one asking them an arithmetic question, and then at the end calculate an overall score for them.
2. The **engagement hub** app. The hub provides centralized engagement management and is separate from any single engagement app. The engagement hub app:
 * stores details of all engagement, including status, summary and detailed results (including scores), links and attachments (documents)
 * reuses results when an existing engagement result for the candidate is available within the expiry time, reducing per-engagement costs and candidate inconvenience
 * stores the tenant's installed engagement apps - for example, the "Microsoft Office proficiency assessment app"
 * stores a tenant-specific list of engagement types within each engagement app - for example "MS Word proficiency - entry level", "MS Excel proficiency - guru"
 * securely mediates engagement app access to views of information about the candidate/application, and prevents engagement apps from probing candidates they are not authorized to access
 * provides a UI for the tenant to map engagement types to specific workflows (e.g., that the "sales skills 101" engagement type is only available for call center jobs), and to mark engagement types as being auto-started for new job applications
3. The applicant tracking system (ATS) app. The ATS holds job applications and displays them, with engagement results, to recruiters/hiring managers. It starts engagements, either automatically or via user action in the embedded menus.

## Diagram

The diagram below shows the apps involved.

````

         +-----+         +----------------+
         | ats |<------->| engagement app |-+
         +-----+         +----------------+ |-+
            /\              +----------------+ |
            |                +----------------+
            |                   |
            \/                  \/
          +------------------------+
          |    engagement hub      |
          +------------------------+
                    /\
                     .
customer             .  (communication via shared database)
tenant               .
~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~~ ~ ~ ~ ~ ~ ~ ~~ ~ ~ ~ ~ ~ ~ ~
vendor               .
tenant               . 
                    \/
           +--------------------------+
           |  engagement vendor app   |
           +--------------------------+

````
           
# Billing and financials

At this time, Talent App Store does not provide any billing services to third parties, so as the developer of an engagement app, you must make your own arrangements for billing tenants who have installed your app. There is no requirement for you to share any revenue you make from your engagement app with TAS.

TAS provides the **engagementhub app** which your app interacts with (to store details of completed engagements). As the vendors of the engagementhub app, TAS charges you, the developer, per completed engagement that your app stores in the engagement hub. Specifically this means each time your app consumes /engagements/byID/{id}/appDetails, with status equal to complete.

There are no charges for partial/incomplete engagements. A single engagement can contain any number of results.

Currently the cost per completed engagement is **$US1.00**.

Like any app in Talent App Store, your app also incurs costs for core API calls, as described at [http://developer.talentappstore.com](http://developer.talentappstore.com).

# Writing your app

## Resources

* Developer documentation, for general information on building TAS apps.
* TAS tenant API documentation, for detailed technical information on the TAS tenant APIs, including the engagement-related APIs.
* TAS core documentation, for detailed technical information on the TAS core APIs. You probably won't need to spend too much time interacting with the core APIs.

## Produce /tenants API

Whenever a tenant clicks "install" on your app, you are notified via an incoming core API call to your POST /tenants endpoint (see coreOut.raml.html under the TAS core documentation).

You should take this opportunity to do any per-customer setup, e.g. inserting into a customers table, creating a record in your customer management system, sending a welcome email, etc.

In the example below, TAS is informing your app that the tenant acme-sandbox-1 has just installed it.

```` 
{
 "shortCode": "acme-sandbox-1",
 "name": "Acme sandbox testing site",
 "contactEmail": "fred@gmail.com",
 "type": "SANDBOX",
 "logoUrl": "https://s3-aws.com/786745987969"  
}
````

### Dealing with unverified tenants

At present there is no tenant vetting process in Talent App Store, and anyone can set up a tenant, and install publicly listed apps, without any type of approval. The intention is to be open, and to reduce the friction for new customers. This means that your new tenant could be a genuine potential customer, a wandering visitor, or a competitor looking at your product.

We recommend therefore that when you receive the incoming call to POST /tenants, you set up a limited demo or read-only account for your new tenant. This way you can let potential customers try out your product, but without incurring any significant costs yourself.

If your app has any capacity to send messages (e.g. outgoing emails or SMS messages), it is important that you do not enable this for demo accounts (except to the tenant contact email), or your app may become a target for spammers and other bad actors. Likewise, if your app allows tenants to host content (web pages, images, videos etc.) then you should limit or disable this functionality for demo accounts to avoid your app being used to host objectionable, illegal, bandwidth-intensive or copyrighted material.

One approach you may choose is to create a demo account, and display a message to the person installing your app asking them to make contact with you out of band (e.g. via email) to have their account upgraded. In this case you might hold a customer status field on your customers table.

## Produce /engagementTypes API

Your engagement app typically gets started when a recruiter selects one of your engagement types from a drop-down menu for some job application.

To keep their local list of your engagement app's engagement types up to date, from time to time (for example, after first install), other apps will call your app's GET /engagementTypes endpoint.

Your app should declare at least one engagement type. However as per above, your approach will vary depending on whether your app supports a one-size-fits-all-tenants model (e.g. "MS Word proficiency"), or a customized approach where you craft specific engagement types for individual tenants (the latter may make it harder for you to provide a meaningful experience for demo accounts of course).

In this example, your app is declaring that it supports a single engagement type, "MS Word proficiency".

````
[
  {
    "key": "mswordprof",
    "title": "MS Word proficiency - basic",
    "daysToExpire": 365,
    "isPassFail": false,
    "candidateSeesResults": false,
    "canReuse": true
  }
]
````

Based on these settings, a candidate will only need to complete this engagement once, no matter how many different jobs they apply for over the next year. Also, the candidate's results are not visible to the candidate themselves.

## Consume /engagementTypes/deltaPings API

From time to time, your app may introduce new engagement types (perhaps the tenant asks you for a new custom engagement type, and you have just delivered it).

When this happens, you need to consume the deltaPings API on every app that produces it (i.e. those apps that care about new engagement types - which will include at least the engagement hub app).

````
// get a list of apps that produce the API (i.e. that want be notified about new engagement types)
GET http://myapp.tazzy.io/core/routes/acme/jobboard/tas/%2fengagementTypes%2fdeltaPings/false

Response:
{
    "producingAppInstalls": [
        {
            "appDeveloper": "tas",
            "app": "engagementhub",
            ...
        },
        {
            "appDeveloper": "anydev",
            "app": "nosyapp",
            ...
        }
    ]
}

// now notify each app
POST http://myapp.tazzy.io/apps/engagementhub/devs/tas/engagementTypes/deltaPings
````

## Produce /landingPage API

Your landing page is reached when the user clicks on your app in the storefront. You might display some kind of dashboard, app settings, etc. Be sure to protect your landing page with SSO and a check for the appropriate role (using admin is most restrictive).

````
{
   "url": "acme.myapp.com/welcome.html"
}
````

## Produce /engagements/byID/{}/tenantDeltaPings API

At some point, an engagement for one of your engagement types will actually be started, for example when a recruiter selects it from a drop-down menu.

That results in an engagement being created in the engagement hub (which coordinates engagements across all engagement apps).

The engagement hub then notifies your app by consuming your endpoint POST /engagements/{}/tenantDeltaPings. Your endpoint receives a message like this:

````
 {
    "operation": "insert"
}
````

In response, your app should now fetch details about the engagement and then do any internal housekeeping for the new engagement, such as creating rows in your own tables, sending messages, etc.

Once finished, your app updates the engagement to indicate it's new state.

Your may also be informed via this API that an engagement has been deleted (e.g. in response to some privacy request), in which case your app should normally clean up by deleting any data held at your end on the engagement.

Your may also be informed via this API that an engagement has been updated (e.g. in response to the tenant putting it on hold), in which case your app should review the tenant normally clean up by deleting any data held at your end on the engagement.

## Consume GET /engagements/byID/{} API

Call this API to get details about the engagement.

## Consume POST /engagements/byID/{}/appDetails API - underway

For this example, let's assume that your app does its thing by having the candidate complete an online assessment. Below, it updates the engagement's status to indicate its underway, and sets the candidate interaction link (indicating the candidate needs to complete some online activity).

````
POST /engagements/byID/{}/appDetails
{
  "status": "In progress",
  "interactionUris": {
    "candidateInteractionUri": "https://myapp.com/cgjde764tghdk",
    "userInteractionUri": null
  }
}
````

## Get candidate input

Your app previously set up a link that the candidate can follow to create an online assessment (of course some engagements, like background checks, may have no candidate component).

At some stage the candidate will follow this link and arrive at your online assessment.

You should protect this web page with SSO, using principal type of candidate. This protects against the link falling into the hands of someone other than the candidate, and means the candidate enjoys a seamless experience as they navigate into your app.

**TODO: sanity check candidate who logs in matches the one the engagement is for.**

## Consume POST /engagements/byID/{}/appDetails API - complete

Once the candidate has completed the online process hosted at your app, your app pushes the results, with the updated status (in this example, the engagement is now complete, but your app might be just posting interim results).

````
POST   
{
  "status": "Complete",
  "interactionUris": {
    "candidateInteractionUri": null,
    "userInteractionUri": null
  },
  "assessmentDetail": {
    "accessPoints": [],
    "assessmentOverallResult": {
      "id": "SALES",
      "passedIndicator": true,
      "description": "Good fit",
      "score": [
        {
          "kind": "ScoreNumeric",
          "value": 75,
          "type": "Raw Score"
        },
        {
          "kind": "ScoreNumeric",
          "value": 56,
          "type": "Percentile"
        }
      ],
      "bandID": "A"
    },
    "assessmentDetailedResults": [
      {
        "id": "SALES_SECT1",
        "passedIndicator": true,
        "description": "Awesome talent"
      }
    ],
    "attachments": [
      {
        "attachmentType": "Sales Assessment",
        "fileUpload": {
          "fileName": "fredsales.cv",
          "data": "kiuhy876huiytf6534df8o6hpuyf746fi8...",
          "via": "device"
        }
      }
    ]
  }
}
````

## Consume GET /candidates/me/homePage

Now your app has done its thing, it should redirect the candidate's browser to the candidate "home page", served by some other app. Their home page might direct them to the next engagement they need to complete, or otherwise keep them updated.

````
GET /candidates/me/homePage
{
   "url": "acme.myats.com/homePage.html"
}
````

# Other scenarios

## Recognising on hold

At any time prior to an engagement being completed, the tenant can place it on hold. Upon this, your engagement app should probably stop any work underway, and wait until the tenant either removes the on hold marking or cancels the engagement altogether.

Your app learns about engagements being placed on hold by producing /engagements/byID/{}/tenantDeltaPings (same as for learning about new engagements).

## Fetching the view

Some engagement apps such as background checking or probity checking apps may need details about the candidate such as their CV, address, name, etc.

Your app can fetch this information by fetching the view for the engagement. A view is a json formatted package containing data embedded (e.g. name, address, answers to screening questions) and linked (e.g. resume/CV, cover letter, attached document(s)).

The tenant can attach a different view to each engagement type, exposing just enough information for the engagement app to do its work.

# HR-XML

The engagement APIs are informed by the work of the HR-XML consortium, but are json-based, designed for communications between apps (microservices) rather than business partners, and designed to work well for very lightweight interactions, e.g. capturing a video.

The HR-XML ScreeningResultTypeCode is not supported, as some of its possible values ('Result'|'SummaryResult'|'Error'|'Message'|'Status'|'ManagementReport'|'MultipleResults') clash with ScreeningStatusCode values (e.g. Error), or are not suited to microservices (e.g. MultipleResults).

The ScreeningResultCode is not supported, as some of its possible values ('Pass'|'Fail'|'Review'|'RecordFound'|'NoRecordFound'|'Clear'|'UnableToContact'| 'UnableToFulfill'|'UnableToVerify'|'Positive'|'Negative') are ambiguous (HR-XML notes that *this set of codes usually would need to be interpretated based on the type of screening and pre-existing understanding between service provider and customer on criteria governing the application of the codes*), e.g. Pass vs Positive.