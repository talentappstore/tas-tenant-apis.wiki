[About career sites](#about-careers-sites)

* [Boards](#boards)

[Produce APIs](#produce-apis)

* [GET /careerSites/forApp](#get-careersitesforapp)

[UI](#ui)

* [Header/common area](#headercommon-area)

* [Job details page](#job-details-page)

 * [LoggedIn filter](#loggedin-filter)

 * [Fetch details for job](#fetch-details-for-a-job)

* [Job search UI](#job-search-ui)

* [Job list/search results pages](#job-listsearch-results-pages)

* [Handling trackers](#handling-trackers)

[Add](#add)

# About career sites

## Boards

An app can host one or more careers sites, e.g. one for graduate recruitment, one for a specific country, etc.

Each site might support:

* static content and employment branding
* browsing and searching for jobs
* viewing details for a specific job
* on a specific job, displaying buttons for other apps, e.g. apply, share, refer, etc.
* on the site as a whole, displaying buttons for other apps, e.g. register

A tenant can designate (via some settings app) any site as the "primary", i.e. the main careers site.

Other apps will typically target the primary board when they create links to jobs (or to the site itself), e.g. links in:

* the main menu of the tenant's web site (i.e. leading to the "careers" section)
* job alert emails
* job board postings
* social media shares

# Produce APIs

## GET /careerSites/forApp

If your app hosts any board that the tenant may want to mark as the primary board (even in the future), or that other apps may want to generate links to, then it must declare some details about that board to other apps by producing (as non-SoT):

````
GET /careerSites/forApp

Response:
[
  {
    "id": 12,
    "label": "Graduate site",
    "homePage": "http://example.com"
  }
]
````

# UI

## Header/common area

Most sites have some kind of header or common area at the top of the page where the candidate's login status etc. is displayed.

Your site should inject HTML for the general buttons in this area, by consuming:

````
GET /actions/byCandidate/anonymous/general

Response:
[
  {
    "app": "myapp",
    "actions": [{
        	"name": "refer",
        "label": "Refer a friend",
        "uri": "https://referrals.com/jobs/1022?tracker=106645",
        "behavior": "redirect",
	"textColor": "dddddd",
	"backgroundColor": "010203",
        "disabled": false
      },
      {
        	"name": "share",
        "label": "Share this job",
        "uri": "https://sharing.com/jobs/1022?tracker=106645",
        "behavior": "modal",
	"textColor": "dddddd",
	"backgroundColor": "010203",
        "disabled": false
      }
    ]
  }
]
````

or if the candidate is logged in:

````
GET /actions/byCandidate/me/general
````

## Job details page

Your site likely serves a "job details page" where the candidate can read the job description and click to apply.

### LoggedIn filter

If your site supports login (a site that doesn't should only display publicly visible jobs), then this page should sit behind a loggedIn filter (as per conventions).

This way a candidate who was logged in at another app (e.g. UberApply) and then linked to here (e.g. by clicking "View job details"), will be asked to log in, which should happen invisibly, and can then (for example) see internal details for the job if they are an internal.

### Fetch details for job

Your site should parse the job's ID from the URL, then use it to consume APIs to get details about the job:

````
GET /jobs/byID/{job}

Response:
{
    "id": 10334355,
    "status": "active",
    "availability": {
        "availableInternally": true,
        "availableExternally": false,
        "applicationCloseDates": {
            "closeDate": "2015-11-05T13:15:30Z",
            "internalCloseDate": "2015-11-05T13:15:30Z",
            "externalCloseDate": "2015-11-05T13:15:30Z"
        },
        "jobPublishDates": {
            "publishDate": "2015-11-05T13:15:30Z"
        }
    },
    "code": "1022NH",
    "title": "Creative Director",
    "shortSummary": "One of the most exciting positions ever offered",
    "country": "AU",
    "categories": [
        {
            "category": 1022,
            "values": [
                10024
            ]
        },
        {
            "category": 1026,
            "values": [
                10044,
                10025,
                10029
            ]
        }
    ]
}



GET /jobs/byID/{job}/description
````

You should display an indicator to show if the job is internal only (to guide internals not to share it).

Your site can render the job using the following logic to handle internal candidates:

- if your site supports login
	- if the candidate is logged in
		- if the candidate is internal
			- if the job is visible internally
				- render the job, with its internal details
			- else
				- render "sorry, this job is not available to internal candidates" message
		- else (public job seeker)
			- if the job is visible externally
				- render the job, with its external details
			- else
				- render "sorry, this job is not visible to external candidates" message
	- else
		- if the job is visible externally
			- render job, with its external details
		- else if the job is visible internally
			- redirect to self with loggedIn param (they may be internal)
			- the loggedIn filter fires and forces login
		- else (not visible at all)
			- render "sorry, this job is no longer available" message
The job's description is in safe markdown and needs to be converted to HTML before display.

Your site should also retrieve all of the job-related values (position description documents, etc.) and render (perhaps in a table):

````
GET /items/toCandidate/anonymous/jobs/{job}

[
  {
    "name": "selfScore",
    "value": {
      "raw": {
        "Travel OK": "Yes"
      },
      "display": "Travel:Y"
    }
  },
  {
    "name": "coverLetter",
    "value": {
      "raw": {
        "data": "iu7g6xswqs6216Ug564fojho7if8dfi876GKJH..",
        "fileName": "coverletter.docx",
        "via": "dropbox.com",
        "burnerUri": "https://acme.superats.com/burnerlinks/uygUy35WEsw2rdcrewd45FtIEsw2rdcrewd45FtI"
      },
      "display": "%3Ca%20href%3D%22https%3A%2F%2Facme.superats.com%2Fburnerlinks%2FuygUy35WEsw2rdcrewd45FtIEsw2rdcrewd45FtI%22%3Ecoverletter.docx%3C%2Fa%3E"
    }
  }
]
````

or if the candidate is logged in:

````
GET /items/toCandidate/me/jobs/{job}
````

Your site should retrieve details of all of the job-related actions (apply button, share button, etc.) and render them:

````
GET /actions/byCandidate/anonymous/jobs/{job}

[
  {
    "app": "myapp",
    "actions": [{
        	"name": "refer",
        "label": "Refer a friend",
        "uri": "https://referrals.com/jobs/1022?tracker=106645",
        "behavior": "redirect",
	"textColor": "dddddd",
	"backgroundColor": "010203",
        "disabled": false
      },
      {
        	"name": "share",
        "label": "Share this job",
        "uri": "https://sharing.com/jobs/1022?tracker=106645",
        "behavior": "modal",
	"textColor": "dddddd",
	"backgroundColor": "010203",
        "disabled": false
      }
    ]
  }
]
````

or if the candidate is logged in:

````
GET /actions/byCandidate/me/jobs/{job}
````

## Job search UI

Most sites will display a screen something like this to allow the user to search for jobs:

````
Location:  |_Balclutha_______|V]
Expertise: |_Sales roles_____|V]
Type:      |_Part-time_______|V]
Keywords:  [______]
[Search]
````

To populate a search UI like this, your board can consume the category APIs:

````
GET /categories

Response:
[
  {
    "id": 10022,
    "key": "ORG",
    "name": "Organization",
    "jobRules": {
      "canMultiSelect": true,
      "leafSelectionOnly": false,
      "mandatory": true
    },
    "candidateRules": {
      "canMultiSelect": true,
      "leafSelectionOnly": false,
      "message": "Please choose carefully",
      "mandatory": true
    }
  },
  {
    "id": 10032,
    "key": "LOCATION",
    "name": "Location",
    "jobRules": {
      "canMultiSelect": true,
      "leafSelectionOnly": false,
      "mandatory": true
    },
    "candidateRules": {
      "canMultiSelect": true,
      "leafSelectionOnly": false,
      "message": "Please choose carefully",
      "mandatory": true
    }
  },
  {
    "id": 10034,
    "name": "Nursing specialization",
    "jobRules": {
      "canMultiSelect": true,
      "leafSelectionOnly": false,
      "mandatory": true
    },
    "candidateRules": {
      "canMultiSelect": true,
      "leafSelectionOnly": false,
      "message": "Please choose carefully",
      "mandatory": true
    }
  }
]


GET /categories/byID/{category}/values

Response:
[
    {
        "id": 10034,
        "name": "Wellington",
        "available": false
    },
    {
        "id": 10032,
        "name": "Auckland",
        "available": true,
        "values": [
            {
                "id": 10036,
                "name": "North Shore",
		        "available": true,
                "values": [
                    {
                        "id": 10037,
                        "name": "Takapuna",
				        "available": true
                    }
                ]
            }
        ]
    }
]
````

## Job list/search results pages

To search/fetch lists of jobs, your site consumes one of:

````
GET /jobs
POST /jobs/searches

Response:
[
    {
        "id": 10334355,
            "status": "active",
        "availability": {
            "availableInternally": true,
            "availableExternally": false,
            "applicationCloseDates": {
                "closeDate": "2015-11-05T13:15:30Z",
                "internalCloseDate": "2015-11-05T13:15:30Z",
                "externalCloseDate": "2015-11-05T13:15:30Z"
            }
        },
        "code": "1022NH",
        "title": "Creative Director",
        "country": "AU",
        "shortSummary": "An amazing opportunity",
        "categories": [
            {
                "category": 1022,
                "values": [
                    10024
                ]
            },
            {
                "category": 1026,
                "values": [
                    10044,
                    10025,
                    10029
                ]
            }
        ]
    },
    {
        "id": 10334356,
            "status": "active",
        "availability": {
            "availableInternally": true,
            "availableExternally": false,
            "applicationCloseDates": {
                "closeDate": "2015-11-05T13:15:30Z",
                "internalCloseDate": "2015-11-05T13:15:30Z",
                "externalCloseDate": "2015-11-05T13:15:30Z"
            }
        },
        "code": "1024NH",
        "title": "Creative Lackey",
        "country": "US",
        "shortSummary": "An amazing opportunity, unrivalled for enjoyment",
        "categories": [
            {
                "category": 1022,
                "values": [
                    10024
                ]
            },
            {
                "category": 1026,
                "values": [
                    10044,
                    10025,
                    10029
                ]
            }
        ]
    }
]
````

Your site should make sure not to display the wrong jobs to the wrong candidates by restricting for availableInternally or availableExternally depending on whether a candidate is logged in and if so whether they are internal or not. This restriction could be done:

by passing "availableInternally = true" to the search
by fetching all jobs then filtering out based on the value of availableInternally
Obviously for security reasons it must not be done client-side.

## Handling trackers

Normally your site should handle trackers as described in tracker.

This means:

creating session trackers
attaching the session tracker to all links your board emits
passing the session tracker to all tracker-aware APIs that your board consumes

# Add

Keyword spec for search
Entry with a job code
Displaying the logged in candidate's name.
Handling internals - grabbing role from incoming SAML assertion - checking IP address - using login - restricting jobs