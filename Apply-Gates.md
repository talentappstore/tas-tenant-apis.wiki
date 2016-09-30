[Apply gate apps](#apply-gate-apps)

[Choosing whether to use SSO](#choosing-whether-to-use-sso)

* [Helping the customer to customize your button(s)](#helping-the-customer-to-customize-your-buttons)

 * [Drag and drop mapping of buttons to jobs](#drag-and-drop-mapping-of-buttons-to-jobs)

 * [App-supplied setup pages](#app-supplied-setup-pages)

[Sequence of events](#sequence-of-events)

* [Tenant installs your app](#tenant-installs-your-app)

* [Your app vs the coordinating app](#your-app-vs-the-coordinating-app)

* [If your app changes the buttons it produces](#if-your-app-changes-the-buttons-it-produces)

* [Candidate views the job](#candidate-views-the-jobs)

* [How gates are applied](#how-gates-are-applied)

* [Candidate completes the pre-apply experience](#candidate-completes-the-pre-apply-experience)
* [Candidate satisfies the gate (non-SSO)](#candidate-satisfies-the-gate-non-sso)
* [Candidate applies](#candidate-applies)
[Setup page](#setup-pages)
[General actions](#general-actions)

# Apply gate apps

An apply gate app lets a customer selectively prevent candidates from applying for selected job(s) until they have successfully completed some qualifying/pre-requisite stage.

Your app acts as a gate - candidates can't apply until your app says so.

Examples:

* Ask candidates to agree to a set of non-negotiables before applying, e.g. mandatory skills
* Only allow candidates to apply who are not from countries with draconian data security laws
* Have candidates complete a culture/fit analysis before applying
An apply gate app works by suppressing the apply button(s) on a job. Once the customer adds your button to a job, the apply buttons no longer appear to the candidate.

Once the candidate has clicked on your button, and then passed your gate - e.g. some kind of quiz within your app - your app marks the candidate as having satisfied the gate and redirects them back to the job. The candidate returns to the job and now sees the apply button(s) and can apply.

Gates can be used for any type of button (print/apply/whatever), but to keep the documentation simple we only talk about apply gates.

# Choosing whether to use SSO

TAS provides an easy way for you to add SSO (single sign on) to your app. If some or all of your app's web pages are SSO protected, then candidates must sign in before they can see them. The actual sign in mechanism is dictated by the customer - for example, candidates might be able to sign in using Facebook, Google or the corporate SAML IdP. Your app does not need to deal with any of the complexities of this. It can just assume that any traffic in to your web pages is from already authenticated candidates, and can grab candidate details (first name,)last name, email address) from http request headers.

SSO is optional, and you can build an apply gate app without it. But using SSO gives you some advantages:

* Without SSO, canny candidates might fail your test, but then just try again straight away. You could prevent this using cookies, but they might try again on a different device (or just clear their cookies). With SSO, you can store the candidate's results keyed with their ID, so you can tell straight away if this is a new or returning candidate.
* In the future APIs will likely allow you to attach results from your test to the candidate's record in another system (e.g. the ATS) so that a recruiter/hiring manager can view them. Those APIs will require that you have the candidate's identity, which you can only get if your app uses SSO. Without this, your app can't attach results (other than a simple "they've passed"). This may or may not be a problem depending on what your app is testing for (e.g if you're just asking the candidate to confirm that they meet some laundry list of pre-requisites, its probably not a problem).

# Helping the customer to customize your button(s)

Whatever button(s) your app produces, the customer may want to customize which jobs it appears on. For example:

* a fancy share button that lets a candidate share the job to github should only show up on IT jobs.
* a button that lets the candidate self-select in for a retail job by completing a basic job simulation of what its like to work in a store should only be displayed on retail jobs.
Its crucial that this mapping of buttons to jobs is as easy and automated as possible for customers.

In particular, having defaults such as "this button always and only appears on retail jobs" is vital. Customers do not want to perform per-job setup, as a large organization will have many jobs being opened by many people, and having a manual step on each job is a significant source of errors. Requiring manual per-job steps also prevents jobs from being copied, or created from templates, or otherwise automatically created.

## Drag and drop mapping of buttons to jobs

Fortunately, as long as your app produces a different button for every purpose, you don't need to deal with mapping your button(s) to jobs at all. Other apps (like switchgear) handle it by giving the customer a drag and drop user interface that they can use to drag your button(s):

* in or out at a global level, so that by default your button will appear or not appear on all jobs
* in or out at a job workflow level, so your button will apepar only on jobs that have a specific workflow (e.g. "retail")
* in or out of a specific job

## App-supplied setup pages

As long as your button doesn't need any additional information, the drag and drop user interface is all the customer needs.

However if your app does have some kind of settings, then you may want to use setup pages.

A setup page is a small HTML page that your app can present to the user right at the point when they drag and drop your button into the global or workflow areas or onto a specific job.

For example, lets say your app is an employee referral app. Employees can click your button on a job and then use your user interface to refer the job to their friends. They get a cash reward if they are hired.

In this example your app might present two separate setup pages:

* when your button is dragged to the global or workflow areas, you capture the minimum, maximum and default cash reward (number fields)
* when your button is dragged or clicked on for a specific job, you capture the actual cash reward for this job

# Sequence of events

This section gives blow by blow dtails of how your app interacts with other apps and the customer through APIs.

## Tenant installs your app

The tenant installs your apply gate app. This triggers other apps (such as the coordinating app - e.g. switchgear) to ask your app about all the buttons it may possibly ever produce for a candidate to see on a job.

Your apply gate app supports this by producing an API that declares its candidate facing buttons:

````
GET /actions/byCandidate/job/possibles/byApp

Response:
[
  {
    "actionName": "qualify",
    "availableToInternals": true,
    "availableToExternals": true,
    "mayRequireSetupFlag": false,
    "semantics": {
      "purpose": "apply",
      "gateBehaviour": {
         "canReuseFlag": true 
      }
    }
  }
]
````

The data that you are passing back in this example is as follows:

* **actionName **is the key for your button. Users recognise your button by this as they perform setup, e.g. controlling which jobs your button appears on. It should be unique among all buttons your app produces (if more than one). If you have only one button, consider using your company or app name.
* The **availableToInternals **and **availableToExternals **fields control whether the user is able to present your button to public job seekers and/or employees.
* In this example, **mayRequireSetupFlag **is false, meaning your app does not have a setup page. This means, for example, that when the tenant says that all of their "sales" jobs should have your button, they don't get to also configure your button at that point (e.g. for a quiz, perhaps add some sales-specific questions).
* For an apply gate like yours, the **semantics **section must be present, along with the **purpose **and the **gateBehaviour **sections. In this case, your button has **canReuse **== true, which means that if a candidate satisfies your app on one job (hence is allowed to apply), and then later applies for another job, they won't need to re-perform your process. For example, if your button is for a company-side culture fit analysis, then there's no need to make the candidate complete that for every job they apply for.

## Your app vs the coordinating app

The tenant may have a number of button-producing apps like yours installed. They may also want different combinations of those buttons shown to different candidates (e.g. internal vs external) on different jobs.

This complexity is handled via a coordinating app (such as switchgear) that manages rolling buttons from all installed apps up into the set that a candidate sees on any particular job.

For example the customers might use switchgear to apply your button to all jobs, just to sales jobs, or just to a specific job (e.g. for testing).

## If your app changes the buttons it produces

Normally the coordinating app (e.g. switchgear) will call the API to learn about your app's buttons at the time your app is installed. That will work fine, as long as your app doesn't change its set of buttons after its been installed.

However if your app does add new buttons (or remove or change existing ones) after install, then it should alert other interested apps of that by consuming:

````
POST /actions/byCandidate/job/possibles/byApp

Response:
[
  {
    "actionName": "qualify",
    "availableToInternals": true,
    "availableToExternals": true,
    "mayRequireSetupFlag": false,
    "semantics": {
      "purpose": "apply",
      "gateBehaviour": {
         "canReuseFlag": true 
      }
    }
  }
]
````

This acts as a hint to switchgear (or any other app that cares) that it should re-scan your possible buttons, since they may have changed.

## Candidate views the job

At runtime, when a candidate views a job, the careers site app asks switchgear for a rollup of all candidate-facing buttons (share, print, apply, etc.).

Switchgear already knows that your button may possibly produce a button - it now asks whether it actually does for this job and candidate, and if so, for the button's precise details (text, color, etc.)

To respond, your app must produce two APIs, one for logged in candidates and one for anonymous ones.

In your response, you pass back button details, like text, color, link, etc.

````
GET /actions/byCandidate/me/jobs/{job}/byName/{action}/byApp
GET /actions/byCandidate/anonymous/jobs/{job}/byName/{action}/byApp

Response:
    {
	"name": "qualify",
      "label": "I want in!",
      "uri": "https://acme.myapplygate.com/jobs/1022?relayPage=blah&tracker=106645",
      "behavior": "redirect",
      "textColor": "111111",
      "backgroundColor": "eeeeee",
      "disabled": false
    }
````

If your app does not use SSO, you'll pass back the same results for both APIs. If you do use SSO, you might respond differently to the /me API - for example, don't show the button at all if the candidate has already completed your test.

In the response above:

* **name **corresponds to the actionName from previously.
* **uri **is the link the user will be led to when they click your button. Since **behaviour **is "redirect", they will be redirected rather than seeing your web page in an iframe inside a modal.
* **textColor **and **backgroundColor **allow you to customise how the button appears, along with **label **and **disabled**.

## How gates are applied

Although you only need to worry about your own button, it can be useful to understand the bigger picture of how switchgear decides which buttons the candiate should see.

At the point the job page is displayed, the coordinating app (e.g. switchgear) will decide which buttons to display on it as follows:

* switchgear already knows all the buttons that may possibly be displayed.
* switchgear now fetches the actual details for your button(s) and all other possible buttons for the job.
* Some of those buttons may return 404 indicating they aren't to be displayed.
* switchgear now has a full list (the "displayable list") of all buttons that wish to be displayed.
* Now switchgear selectively removes buttons as follows
* switchgear filters out any displayable buttons that:
 * have a purpose (like "apply"); and
 * are not gate buttons; and
 * where there exists at least one displayable gate button for that purpose which is not yet satisfied (e.g., your button).
In other words, switchgear won't display any apply buttons if there is at least one apply gate that the candidate hasn't completed.
* Switchgear then filters out all but the first unsatisfied gate button for each purpose. So if there were 10 gates the candidate had to get through before they could apply, they would only see each gate after completing the previous one.

## Candidate completes the pre-apply experience

The candidate now clicks on your button. They are redirected to the link you passed back in the API call previously.

They now arrive at your app's web site, where they do their thing, whatever that is (e.g. complete an online quiz).

If your app uses SSO (maybe to save the candidate's data so they can start the quiz on a mobile device and complete it on desktop), then your link will be to an SSO-protected page within your app.

At some stage (e.g. after passing the quiz) your apply gate app decides that the candidate should now be allowed to apply.

There are two ways that your app can signal that a candidate has satisfied your gate.

If your app uses SSO, you can call the satisfy API directly:

````
POST /actions/byCandidate/me/jobs/{job}/satisfy/{actionName}
````

If your app does not use SSO, your app requests a "satisfy link" from switchgear, and then redirects the candidate there:

````
GET /actions/byCandidate/anonymous/jobs/{job}/satisfyLink/{actionName}?relayPage=blah&tracker=blah?message=Good+news

Response:
https://acme.prequalify.com/jobs/10032?secret=87686kjhkg78587ykjh
````

In this example:

**relayPage** should be the same relayPage that was passed in to your button, since that's where we want to lead the candidate back to after they've completed the satisfy operation.
**message** is a message telling the candidate they've completed your process, whatever that is.

## Candidate satisfies the gate (non-SSO)

When your app does not use SSO, you can't make the API call to record the pass directly. Instead, your app requests a satisfy link, then redirects the candidate to the satisfy page. The page requires them to authenticate using the normal candidate SSO (Facebook, LinkedIn, email, etc.), then immediately marks the candidate as satisfied and redirects them to the relay page.

````
+---------------
|
| Congratulations! You're a savvy dude.
| [Proceed to job]
| 
+-----------------
````

## Candidate applies

The candidate clicks back to the job, and the apply button is now visible. Candidate applies.

# Setup page

If the button requires some per-job or default setup then a setup page can be declared. The tenant will be prompted to complete setup when the add the button to a job or as a default for a group of jobs.

# General actions

As well as adding gates onn job actions, you can also gate general actions (such as registering).

GET /actions/byCandidate/me/general/byName/{action}/byApp
GET /actions/byCandidate/anonymous/general/byName/{action}/byApp