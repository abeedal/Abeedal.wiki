Test Script Tab


Created by [mark.gamble](https://racingpost.atlassian.net/wiki/people/60537599311e270068e1097d?ref=confluence&src=profilecard)
Last updated: [Jul 21, 22](https://racingpost.atlassian.net/wiki/pages/diffpagesbyversion.action?pageId=3268575253&selectedPageVersions=2&selectedPageVersions=3)1 min read
15 people viewed
Test Script
When Test script tab is selected the default view is Type: Step-by-Step, we DO NOT use this Type so you must select BDD - Gherkin from the Type Drop Down


This is where the test steps (Gherkin) are added, these test steps follow the exact same rules that exist when adding scenarios to a feature file

Language use

First person “I” must be used rather than 3rd person “user”

Use  “I navigated to”  rather than “go to” / “am on” / “can see” 

Use “Select” rather than “Click” or “Tap” as this is generic across both Web & App

Use CTA rather than “Button” or “Link” as this is generic across both Web & App, and less likely to change should the UI / Design change.

Steps need to always be definititve and use “Will”,  “Must”, “Can”, “is” the world “Should” must never be used


Steps define the actions and validations of the test and mirror the Acceptance criteria (AC) of a user story

Given steps define state, i.e. where the app needs be to be to complete the step. This can include Data setup, user navigation, must not duplicate but can override a Background Step (e.g load specific data or Navigate to a new screen) and always assume that the Background step is the starting state of the test


Given "Sweet Leaf" is a non-runner

Given I have navigated to the "12:15" race at 'App Tampa Bay' racecard

Given I have added '3' selections to the betslip

Given I am logged into <bookmaker>
When steps define an action/interaction that must happen to enable the test to complete. These are always specific and singular, e.g click a button, set a value, navigate to a particular piece of data, 


When I select 'Betslip' CTA from the Navigation bar

When I enter an amount into the single bet on the betslip

When the Next Race CTA is Selected
When statements can be optional if the Given statement(s) get the  to the app/data state required without another specific action


Given I have navigated to the "12:15" race at 'App Tampa Bay' racecar
And runner "Sweet Leaf" is a non-runner
Then runner 'Sweet leaf" is displayed as a non-runner
Then  steps define a particular validation(s) that needs to occur (e.g. X data is displayed, X element is in a selected state,, user is return to X Screen)


Then runner "Sweet Leaf" is shown as a non-runner on the racecard

Then the EW returns are correctly calculated

Then the Next race is displayed
And steps are expansion of Given / Then steps only and must follow the same rules when applied to each.  'And' Statements must never be used to extend a When step.  


Given I have navigated to the "12:15" race at 'App Tampa Bay' racecar
And runner "Sweet Leaf" is a non-runner

Then the Next race is displayed
And the race time is correct

 

Zephyr Scale supports BDD fully so you can include Examples tables and Data tables in the same way you can when creating a scenario in a feature file. 

Examples Table

You do not need to identify a test as a Scenario Outline when writing it, by including an Examples: table in the script, Scale is able to identify the test as an Outline from this.

When including Examples table you should follow the same guidance that have been defined for feature file creation

Use Examples Table, only if the scenario needs to be repeated for a set of distinct values. All scenario outlines must have an 


  Given I have added <number> selections in the betslip
  And <number> selections count are displayed in the betslip
  And the bet types is displayed as <betType>
  Examples:
  |number|betType   |
  |1     |Single x1 |
  |2     |Singles x2| 
  |9     |Singles x9|  
Naming Table Row headers  Example Tables - All tables rows should be named as though they are a coding variable . This means they need to be clear, be related to the value or data element in the UI and be camelCased <See examples above>


Data Tables

Use Data Tables to include more than one parameter across a scenario

when the test needs very specific data to exist



    Given I have navigated to the Horse profile for runner "Sweet Leaf"
    And the runner has the following Breeding information
    |sire     |dam       |damSire | 
    |Solitude |Sugar Leaf |Shergar    |
    When...
    Then...
when the test needs to validation of a specific Data/UI set to be done on a single screen/page.


 Given I have navigated to the "12:15" race at 'App Tampa Bay' racecard
  And "Sweet leaf" is a runner
  And horse Profile data for runner "Sweet leaf" exists
  When I select runner "Sweet Leaf"
  Then the horse profile screen is displayed
  And I see the following info for "Sweet Leaf" on the horse profile screen
    | label            | value        |
    | horseAge         | 5yo          |
    | horseDateOfBirth | (10 Mar 15)  |
    | horseSex         | Gelding      |
    | horseColour      | Bay or Brown |
Naming Table Row headers  Data Tables - All tables rows should be named as though they are a coding variable . This means they need to be clear, be related top the value or data element in the UI and be camelCased <See examples above>


 

Zephyr Scale will validate Gherkin language and will not allow the test to be saved if the format fails validation

Each test MUST only contain one set of Gherkin steps, this is a requirement to enable us to properly integrate zephyr scale with our automation frameworks and Build pipelines via Jenkins. It also enables us to export tests out of scale directly as feature files.

 

Add label




Traceability Tab


Created by [mark.gamble](https://racingpost.atlassian.net/wiki/people/60537599311e270068e1097d?ref=confluence&src=profilecard)
Jul 20, 223 min read
12 people viewed

The Traceability Tab enables us to set the link directly between a test and the Jira Ticket(s) the test is covering.

ALL Tests must link back to a ticket

We only link tests to User Story’s, Tasks and Bugs, this ability to link is generally managed via the Base config, however we need to be aware that the Base config may vary from project to project.

If you have accessed the Create Test form directly from a user story, the traceability will be generated automatically for you by Zephyr Scale

Issues
When creating a Issue link there are 2 available options

Create: 


Search for existing: 


As QA’s we only use the Search for existing option 

Once Search for existing is selected you will see a search dialog appear


This enables you to manage what and where you search.

you can set a specific project using the Projects drop down(Defaults to All)

You can run text search 

You can search for a Jira Ticket Key (e.g. JP-4018)

You can switch to advanced view and search via JQL (Jira Query Language)

Once you see a list of results / a specific story you select the check box next to the story(s) you wish to create a link to and select add. 

This will now display the relevant user ticket in the traceability Issues List


Web Links
You can also add a specific web link if the test is relevant to a specif URL, website page etc. This is not an often used option. To do this click on the Search icon


 

This will open a pretty standard looking Create web link dialog


Enter the relevant URL and a basic description and select Save. This will then add the link to the traceability Web Links list


 

Add label






<div data-testid="title-wrapper" style="margin: 0px; padding: 0px; color: rgb(9, 30, 66); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div data-test-id="page-content-header" data-testid="page-content-header" class="css-qrgfm0 e1vqopgf0" style="margin: 0px auto; padding: 0px; display: block; box-sizing: border-box; min-height: 120px; width: 760px; max-width: 760px; word-break: break-word; overflow-wrap: break-word; background-image: none; background-size: auto; background-color: var(--ds-surface, #FFFFFF); border-radius: 0px;"><h1 id="title-text" data-test-id="title-text" data-testid="title-text" class="css-1jlj55p e1vqopgf1" style="margin: 0px; padding: 5px 0px 0px; font-size: 28px; font-style: inherit; line-height: 1.25; color: var(--ds-text, #172b4d); font-weight: normal; letter-spacing: -0.01em; text-transform: none; word-break: break-word; overflow-wrap: break-word; min-height: 35px; cursor: pointer; display: flex;">Importing tests from CSV</h1><div class="_1wyb1crf _syaz1fw9 _vwz4bs82 _19pkgktf _2hwxidpf _otyrgktf _18u0idpf _1e0c1txw page-metadata-modification-info" data-test-id="page-main-div" style="margin: 20px 0px; padding: 0px; display: flex; font-size: 9pt; line-height: 1.5; color: var(--_1b5y5cj); --_1b5y5cj:var(--ds-text-subtle, #6B778C);"><div class="_19pk1l7b" style="margin: 3px 0px 0px; padding: 0px;"><ul aria-label="avatar group" class="css-1n6q81t" style="margin-top: 0px; margin-right: 8px; margin-bottom: ; margin-left: ; padding: var(--ds-space-0, 0px); display: flex; line-height: 1; list-style-type: none !important;"><li class="css-1rr4y08" style="margin-top: ; margin-bottom: ; margin-left: ; margin-right: -8px;"><div role="presentation" style="margin: 0px; padding: 0px;"><span aria-expanded="false" aria-haspopup="true" role="" tabindex="0"><button data-testid="avatarWrapperTestId" class="css-1w9tv18 e1wyqlt60" style="font-family: inherit; cursor: pointer; background-color: transparent; border-width: 0px; padding: 0px;"><div style="margin: 0px; padding: 0px; display: inline-block; position: relative; outline: 0px;"><span class="css-toxrcg" style="height: 32px; width: 32px; -webkit-box-align: stretch; align-items: stretch; background-color: var(--ds-surface-overlay, #FFFFFF); border-radius: 50%; box-sizing: content-box; cursor: inherit; display: flex; flex-direction: column; -webkit-box-pack: center; justify-content: center; outline: none; overflow: hidden; position: static; transform: translateZ(0px); transition: transform 200ms ease 0s, opacity 200ms ease 0s; box-shadow: 0 0 0 2px var(--ds-surface-overlay, #FFFFFF); border: none; margin: var(--ds-space-025, 2px); padding: var(--ds-space-0, 0px); font-size: inherit; font-family: inherit;"><img src="https://racingpost.atlassian.net/wiki/aa-avatar/60537599311e270068e1097d" alt="" class="css-13ep12v" style="margin: 0px; padding: 0px; border: 0px; display: flex; width: 31.9957px; height: 31.9957px; flex: 1 1 100%; border-radius: 50%;"></span></div></button></span></div></li></ul></div><div class="_19pkidpf _2hwxidpf _otyridpf _18u019bv _1bsb1osq _59381r31 _yha2glyw _1nmznqa1 _43ds1thb _p03c1u8g _oavv1u8g _oxk41u8g _1cay1u8g _7hxb1r31 _9m7f1r31 _rfqo1r31 _qfs11r31 _15zv8stv _w7sw8stv _1bgk8stv _s41o8stv _1xvinqa1 _15a9nqa1 _1t0pnqa1 _1k6pnqa1" style="margin: 0px 0px 0px 10px; padding: 0px; width: 714.013px; --_f13nei:var(--ds-link, #6B778C); --_3s5f1m:var(--ds-link-pressed, #6B778C);"><div class="_1e0c1ule _m31q1r31 _5xsmglyw _u1kenqa1 _7qx01thb _p03c1u8g _oavv1u8g _oxk41u8g _1cay1u8g _7hxb1r31 _9m7f1r31 _rfqo1r31 _qfs11r31 _15zv8stv _w7sw8stv _1bgk8stv _s41o8stv _1xvinqa1 _15a9nqa1 _1t0pnqa1 _1k6pnqa1" style="margin: 0px; padding: 0px; display: block; --_f13nei:var(--ds-link, #6B778C); --_3s5f1m:var(--ds-link-pressed, #6B778C);"><span>Created by<span> </span><span aria-expanded="false" aria-haspopup="true" role="" tabindex="0"><a href="https://racingpost.atlassian.net/wiki/people/60537599311e270068e1097d?ref=confluence&amp;src=profilecard" target="_blank" rel="noreferrer" style="color: var(--_f13nei); text-decoration: none solid currentcolor;">mark.gamble</a></span></span></div><div style="margin: 0px; padding: 0px;"><div data-test-id="page-last-modified" class="_1e0c1o8l _299m1dk0" style="margin: 0px; padding: 0px; display: inline-block;"><span>Last updated:<span> </span><a href="https://racingpost.atlassian.net/wiki/pages/diffpagesbyversion.action?pageId=3269165059&amp;selectedPageVersions=10&amp;selectedPageVersions=11" style="color: var(--_f13nei); text-decoration: none solid currentcolor;">Aug 22, 22</a></span></div><span class="css-frae37 evl2q7h0" style="margin-right: 5px; padding-left: 3px; color: var(--ds-text-subtlest,--ds-text-subtlest);"><span role="presentation"><span>4 min read</span></span></span><span aria-haspopup="true"><span data-testid="analytics-byline" class="css-11nevcc" style="display: inline-block; color: var(--ds-text-subtle, #6B778C); font-weight: 400; margin-right: 5px; padding-left: 3px;"><button class="css-1oa71x" type="button" tabindex="0" style="font-family: inherit; -webkit-box-align: baseline; align-items: baseline; border-width: 0px; border-radius: 3px; box-sizing: border-box; display: inline-flex; font-size: inherit; font-style: normal; font-weight: unset; max-width: 100%; position: relative; text-align: center; text-decoration: none; transition: background 0.1s ease-out 0s, box-shadow 0.15s cubic-bezier(0.47, 0.03, 0.49, 1.38) 0s; white-space: nowrap; background: var(--ds-background-neutral-subtle, none); cursor: pointer; height: auto; line-height: inherit; padding: 0px; vertical-align: baseline; width: auto; -webkit-box-pack: center; justify-content: center; color: var(--ds-text-subtle, #6B778C) !important;"><span class="css-1gd7hga" style="opacity: 1; transition: opacity 0.3s ease 0s; margin: 0px; -webkit-box-flex: 1; flex-grow: 1; flex-shrink: 1; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;"><span class="css-17jbbt5" style="margin-right: 4px; vertical-align: middle;"><span aria-hidden="true" class="css-1wits42" style="display: inline-block; flex-shrink: 0; line-height: 1; width: 16px; height: 16px; --icon-primary-color:currentColor; --icon-secondary-color:var(--ds-surface, #FFFFFF);"><svg width="24" height="24" viewBox="0 0 24 24" role="presentation"><g fill="currentColor"><path d="M21 17H4.995C4.448 17 4 16.548 4 15.991V6a1 1 0 10-2 0v9.991A3.004 3.004 0 004.995 19H21a1 1 0 000-2zm-3-8v3a1 1 0 002 0V8a1 1 0 00-1-1h-4a1 1 0 000 2h3z"></path><path d="M13.293 13.707a1 1 0 001.414 0l4-4a1 1 0 10-1.414-1.414L14 11.586l-2.293-2.293a1 1 0 00-1.414 0l-4 4a1 1 0 001.414 1.414L11 11.414l2.293 2.293z"></path></g></svg></span></span><span>16 people viewed</span></span></button></span></span><span data-webitem-location="system.content.byline"></span></div></div></div></div></div><div style="margin: 0px; padding: 0px; color: rgb(9, 30, 66); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div id="content" data-inline-comments-target="true" data-testid="page-content-only" class="highlighter-context page view" style="margin: 0px; padding: 0px; box-sizing: border-box; clear: none !important; position: static !important;"><div class="_1bsb1osq _19pkidpf _2hwx1wug _otyridpf _18u01wug" style="margin: 0px auto; padding: 0px; width: 1150.91px;"><div style="margin: 0px; padding: 0px;"><div data-testid="pageContentRendererTestId" id="main-content" class="wiki-content css-q12xh8 e4p5jys0" data-test-appearance="full-page" style="margin: 0px; padding: 0px;"><div class="renderer-overrides" style="margin: 0px; padding: 0px;"><div class="ak-renderer-wrapper css-2c6ch1" style="margin: 0px; padding: 0px; position: relative; width: 1150.91px;"><div style="margin: 0px; padding: 0px; display: block; width: 1150.91px; position: absolute;"></div><div class="css-nxqsc4" style="margin: 0px auto; padding: 0px 32px; font-size: 16px; line-height: 1.5rem; color: var(--ds-text, #172B4D); max-width: 760px; overflow-wrap: break-word; white-space: pre-wrap;"><div class="ak-renderer-document" style="margin: 0px; padding: 0px;"><p data-renderer-start-pos="1" style="margin: 0px; padding: 0px; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;">Zephyr scale supports the importing of testcases from csv files. This enables us to create lots of test cases in a single location and then import them all at once. This reduces the manual clicks and effort required that might be needed to create many test cases via the create Tests form.</p><h2 id="Template" data-renderer-start-pos="292" style="margin: 1.8em 0px 0px; padding: 0px; font-size: 1.43em; font-style: inherit; line-height: 1.2; color: var(--ds-text, var(--ds-text, #172B4D)); font-weight: 500; letter-spacing: -0.008em; text-transform: none; scroll-margin-top: 56px; border-bottom-color: var(--ds-border, #cccccc);">Template<span role="presentation" class="heading-anchor-wrapper" style="position: absolute; height: 1.2em; margin-left: 6px;"><button aria-label="Copy link to heading" class="css-779anb" style="font-family: inherit; display: inline; outline: none; background-color: transparent; border: none; color: var(--ds-icon, #42526E); cursor: pointer; right: 0px; padding-left: 0px; padding-right: 0px; opacity: 0; transform: translate(-8px, 0px); transition: opacity 0.2s ease 0s, transform 0.2s ease 0s;"><span role="img" aria-label="Copy" class="css-1afrefi" style="display: inline-block; flex-shrink: 0; line-height: 1; width: 24px; height: 24px; --icon-primary-color:var(--ds-icon-subtle, #6B778C); --icon-secondary-color:var(--ds-surface, #FFFFFF);"><svg width="24" height="24" viewBox="0 0 24 24" role="presentation"><g fill="currentColor" fill-rule="evenodd"><path d="M12.856 5.457l-.937.92a1.002 1.002 0 000 1.437 1.047 1.047 0 001.463 0l.984-.966c.967-.95 2.542-1.135 3.602-.288a2.54 2.54 0 01.203 3.81l-2.903 2.852a2.646 2.646 0 01-3.696 0l-1.11-1.09L9 13.57l1.108 1.089c1.822 1.788 4.802 1.788 6.622 0l2.905-2.852a4.558 4.558 0 00-.357-6.82c-1.893-1.517-4.695-1.226-6.422.47"></path><path d="M11.144 19.543l.937-.92a1.002 1.002 0 000-1.437 1.047 1.047 0 00-1.462 0l-.985.966c-.967.95-2.542 1.135-3.602.288a2.54 2.54 0 01-.203-3.81l2.903-2.852a2.646 2.646 0 013.696 0l1.11 1.09L15 11.43l-1.108-1.089c-1.822-1.788-4.802-1.788-6.622 0l-2.905 2.852a4.558 4.558 0 00.357 6.82c1.893 1.517 4.695 1.226 6.422-.47"></path></g></svg></span></button></span></h2><p data-renderer-start-pos="302" style="margin: 0.75rem 0px 0px; padding: 0px; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;">To create an importer for test cases open and save the following Template (XLSX) file</p><p data-renderer-start-pos="389" style="margin: 0.75rem 0px 0px; padding: 0px; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;"><span data-inline-card="true" data-card-url="https://docs.google.com/spreadsheets/d/14y_bc7Wy6WANkxUe1CZR_4G8UVlw59zi/edit?usp=sharing&amp;ouid=113762480225117696656&amp;rtpof=true&amp;sd=true"><span class="loader-wrapper"><span><span aria-expanded="false" aria-haspopup="true" data-testid="hover-card-trigger-wrapper"><span data-testid="inline-card-unauthorized-view" class="css-1bn2yny e92dmmh1" style="line-height: 16px; padding: 1px 0.24em 2px; display: inline; -webkit-box-decoration-break: clone; border-radius: 3px; color: var(--ds-link,#0052CC); background-color: var(--ds-surface-raised,white); box-shadow: var(--ds-shadow-raised,0 1px 1px rgba(9,30,66,0.25),0 0 1px 1px rgba(9,30,66,0.13)); user-select: text; transition: all 0.1s ease-in-out 0s;"><span data-testid="inline-card-icon-and-title" class="css-1awfwlv e14lsucj2" style="white-space: pre-wrap; word-break: break-all; color: var(--ds-text-subtle, #42526E);"><a href="https://docs.google.com/spreadsheets/d/14y_bc7Wy6WANkxUe1CZR_4G8UVlw59zi/edit?usp=sharing&amp;ouid=113762480225117696656&amp;rtpof=true&amp;sd=true" class="css-7yb0z4 e846n4e3" style="color: var(--ds-link, #0052cc); text-decoration: none;"><span class="css-1n3444m e14lsucj6" style="margin-right: 4px; position: relative; display: inline-block;"><span class="css-w2w4jx e14lsucj7" style="width: 14px; height: 0px; display: inline-block; opacity: 0;"></span><img class="smart-link-icon css-qq5phv ewpob9m0" src="https://developers.google.com/drive/images/drive_icon.png" data-testid="inline-card-icon-and-title-image" style="margin: 0px 4px 0px 0px; padding: 0px; border: 0px; height: 14px; width: 14px; border-radius: 2px; user-select: none; position: absolute; top: 7.99716px; left: 6.99574px; transform: translate(-50%, -50%);"></span><span class="smart-link-title-wrapper css-0 e14lsucj8">https://docs.google.com/spreadsheets/d/14y_bc7Wy6WANkxUe1CZR_4G8UVlw59zi/edit?usp=sharing&amp;ouid=113762480225117696656&amp;rtpof=true&amp;sd=true</span></a><span class="css-gk8y6p e846n4e1" style="color: var(--ds-text-subtlest,#6B778C);"> - <span class="css-1tmir92 css-1x8e5r4 e846n4e0" data-testid="button-connect-account" type="button" tabindex="0" style="-webkit-box-align: baseline; align-items: baseline; border-width: 0px; border-radius: 3px; box-sizing: border-box; display: inline !important; font-size: inherit; font-style: normal; font-family: inherit; font-weight: 500; max-width: 100%; position: relative; text-align: initial !important; text-decoration: none; transition: background 0.1s ease-out 0s, box-shadow 0.15s cubic-bezier(0.47, 0.03, 0.49, 1.38) 0s; white-space: nowrap; background: var(--ds-background-neutral-subtle, none); cursor: pointer; height: auto; line-height: inherit; padding: 0px; vertical-align: baseline; width: auto; -webkit-box-pack: center; justify-content: center; outline: none; color: var(--ds-text-subtle, #6B778C) !important;"><span class="css-1gd7hga" style="opacity: 1; transition: opacity 0.3s ease 0s; margin: 0px; -webkit-box-flex: 1; flex-grow: 1; flex-shrink: 1; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; display: inline;"><span style="overflow: initial; text-overflow: initial; white-space: initial;">Connect your Google account</span></span></span></span></span></span></span></span></span></span> </p><p data-renderer-start-pos="393" style="margin: 0.75rem 0px 0px; padding: 0px; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;">open the template above Select File / Create Copy</p><p data-renderer-start-pos="444" style="margin: 0.75rem 0px 0px; padding: 0px; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;">give the copy a sensible name (e.g. Accounts Tests import.xlsx)</p><h3 id="Template-Fields" data-renderer-start-pos="509" style="margin: 2em 0px 0px; padding: 0px; font-size: 1.142em; font-style: inherit; line-height: 1.5; color: var(--ds-text, var(--ds-text, #172B4D)); font-weight: var(--ds-font-weight-semibold, 600); letter-spacing: -0.006em; text-transform: none; scroll-margin-top: 56px;">Template Fields<span role="presentation" class="heading-anchor-wrapper" style="position: absolute; height: 1.25em; margin-left: 6px;"><button aria-label="Copy link to heading" class="css-779anb" style="font-family: inherit; display: inline; outline: none; background-color: transparent; border: none; color: var(--ds-icon, #42526E); cursor: pointer; right: 0px; padding-left: 0px; padding-right: 0px; opacity: 0; transform: translate(-8px, 0px); transition: opacity 0.2s ease 0s, transform 0.2s ease 0s;"><span role="img" aria-label="Copy" class="css-1afrefi" style="display: inline-block; flex-shrink: 0; line-height: 1; width: 24px; height: 24px; --icon-primary-color:var(--ds-icon-subtle, #6B778C); --icon-secondary-color:var(--ds-surface, #FFFFFF);"><svg width="24" height="24" viewBox="0 0 24 24" role="presentation"><g fill="currentColor" fill-rule="evenodd"><path d="M12.856 5.457l-.937.92a1.002 1.002 0 000 1.437 1.047 1.047 0 001.463 0l.984-.966c.967-.95 2.542-1.135 3.602-.288a2.54 2.54 0 01.203 3.81l-2.903 2.852a2.646 2.646 0 01-3.696 0l-1.11-1.09L9 13.57l1.108 1.089c1.822 1.788 4.802 1.788 6.622 0l2.905-2.852a4.558 4.558 0 00-.357-6.82c-1.893-1.517-4.695-1.226-6.422.47"></path><path d="M11.144 19.543l.937-.92a1.002 1.002 0 000-1.437 1.047 1.047 0 00-1.462 0l-.985.966c-.967.95-2.542 1.135-3.602.288a2.54 2.54 0 01-.203-3.81l2.903-2.852a2.646 2.646 0 013.696 0l1.11 1.09L15 11.43l-1.108-1.089c-1.822-1.788-4.802-1.788-6.622 0l-2.905 2.852a4.558 4.558 0 00.357 6.82c1.893 1.517 4.695 1.226 6.422-.47"></path></g></svg></span></button></span></h3><p data-renderer-start-pos="526" style="margin: 0.75rem 0px 0px; padding: 0px; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;">As you will see there are a number of columns that match various fields in the create test case form.</p><div class="css-79elbk" style="margin: 0px; padding: 0px; position: relative; clear: both;"></div><div class="pm-table-container with-shadow-observer" data-layout="default" style="margin: 0px auto 16px; padding: 0px; position: relative; box-sizing: border-box; clear: both; z-index: 0; transition: all 0.1s linear 0s; display: flex; width: inherit;"><div class="pm-table-wrapper" style="margin: 0px; padding: 0px; overflow-x: auto; display: flex;"><div class="sentinel-left" style="margin: 0px; padding: 0px; height: calc(100% - 24px); width: 0px; min-width: 0px;"></div>

Field | Description | Example
-- | -- | --
Project area | Specific workstream of the project the test is related to | Janus AppPicksWise Web
Feature Area | Functional area of the App - needs to match the defined structure here Test case folder structure and naming conventions | NavigationAdminBetlslip
User Story ID | Jira Key for the User story the test will cover | JP-5958AFF-1011
User Story | User story Title | Ability to search horse name and show results
Folder (auto generated) | Sets the location at which the test will be created in the Zephyr scale tests structure, the data in this fields is generated automatically from the previous fields and should never be edited manually | N/A
User Story Definition | The User story as defined in the Jira Ticket | As a Product ownerI want to provide an ability for the user to search for any Horse Profile on Racing Post AppSo that they can quickly view the Horse profile from the Home and Racing Index screen
Scenario Title | Scenario Title (as it would be in a feature file) - These MUST be unique per Row | The user selects the search icon
Background | Preconditional steps | Given I am Logged in to a bookmakerAnd I have a valid account Balance
Test Script (BDD) | Test Steps to be followed:You can include Exaples tables and data tables here in the same format you would in the create test form or Feature file | Given the user is navigated to <screen>When the user views the top navigation section on this <screen>Then they will see the search icon as per the following designsExamples:\|screen\|\|Home\|\|Index\|
Automation Tags | indicator as to what test suite(s) this test is to be used in - guidance here : Automation Tagging Strategy | @SMOKE@INT_GREEN@Manual
Status | Initial status of the test on import - Standard is to import as Draft, but if known others can be used too, options are defined in the Test Statuses section of the Base configuration documentation. | DraftReadyAutomation CandidateManual
Priority | The importance of the test as defined here (TBD) | UrgentHigh MediumLow
labels | Searchable identifiers to improve ability to search / filter tests when creating test cycles or executing tests. Does not like spaces so keep to single words or replace spaces with '-' |  
Approved | Boolean value that Indicates test has been reviewed. Should only be true for tests not in Draft state | True

<div class="sentinel-right" style="margin: 0px; padding: 0px; height: calc(100% - 24px); width: 0px; min-width: 0px;"></div></div></div><div class="ak-editor-panel css-2yylw6" data-panel-type="info" style="margin: 0.75rem 0px 0px; padding: 8px; border-radius: 3px; min-width: 48px; display: flex; position: relative; -webkit-box-align: baseline; align-items: baseline; word-break: break-word; background-color: var(--ds-background-accent-blue-subtlest, #DEEBFF); color: inherit; clear: both;"><div class="ak-editor-panel__icon" style="margin: 0px; padding: 0px 8px 0px 0px; flex-shrink: 0; height: 24px; width: 24px; box-sizing: content-box; text-align: center; user-select: none; color: var(--ds-icon-information, #0052CC);"><span role="img" aria-label="Panel info" class="css-snhnyn" style="display: inline-flex; flex-shrink: 0; line-height: 1; vertical-align: middle; --icon-primary-color:currentColor; --icon-secondary-color:var(--ds-surface, #FFFFFF);"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" role="presentation"><path fill-rule="evenodd" clip-rule="evenodd" d="M12 22C9.34784 22 6.8043 20.9464 4.92893 19.0711C3.05357 17.1957 2 14.6522 2 12C2 9.34784 3.05357 6.8043 4.92893 4.92893C6.8043 3.05357 9.34784 2 12 2C14.6522 2 17.1957 3.05357 19.0711 4.92893C20.9464 6.8043 22 9.34784 22 12C22 14.6522 20.9464 17.1957 19.0711 19.0711C17.1957 20.9464 14.6522 22 12 22V22ZM12 11.375C11.6685 11.375 11.3505 11.5067 11.1161 11.7411C10.8817 11.9755 10.75 12.2935 10.75 12.625V15.75C10.75 16.0815 10.8817 16.3995 11.1161 16.6339C11.3505 16.8683 11.6685 17 12 17C12.3315 17 12.6495 16.8683 12.8839 16.6339C13.1183 16.3995 13.25 16.0815 13.25 15.75V12.625C13.25 12.2935 13.1183 11.9755 12.8839 11.7411C12.6495 11.5067 12.3315 11.375 12 11.375ZM12 9.96875C12.4558 9.96875 12.893 9.78767 13.2153 9.46534C13.5377 9.14301 13.7188 8.70584 13.7188 8.25C13.7188 7.79416 13.5377 7.35699 13.2153 7.03466C12.893 6.71233 12.4558 6.53125 12 6.53125C11.5442 6.53125 11.107 6.71233 10.7847 7.03466C10.4623 7.35699 10.2812 7.79416 10.2812 8.25C10.2812 8.70584 10.4623 9.14301 10.7847 9.46534C11.107 9.78767 11.5442 9.96875 12 9.96875Z" fill="currentColor"></path></svg></span></div><div class="ak-editor-panel__content" style="margin: 1px 0px; padding: 0px; flex: 1 0 0px; min-width: 0px;"><p data-renderer-start-pos="4680" style="margin: 0px; padding: 0px; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;">It is sensible to create a temp folder in scale to complete the first few imports into so if there are a lot of errors the imported tests can be easily found and either fixed in situ  / archived and re-imported. Once import is successful then the tests can be moved to the correct location in the test case structure.</p></div></div><div class="ak-editor-panel css-2yylw6" data-panel-type="warning" style="margin: 0.75rem 0px 0px; padding: 8px; border-radius: 3px; min-width: 48px; display: flex; position: relative; -webkit-box-align: baseline; align-items: baseline; word-break: break-word; background-color: var(--ds-background-accent-yellow-subtlest, #FFFAE6); color: inherit; clear: both;"><div class="ak-editor-panel__icon" style="margin: 0px; padding: 0px 8px 0px 0px; flex-shrink: 0; height: 24px; width: 24px; box-sizing: content-box; text-align: center; user-select: none; color: var(--ds-icon-warning, #FF991F);"><span role="img" aria-label="Panel warning" class="css-snhnyn" style="display: inline-flex; flex-shrink: 0; line-height: 1; vertical-align: middle; --icon-primary-color:currentColor; --icon-secondary-color:var(--ds-surface, #FFFFFF);"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" role="presentation"><path fill-rule="evenodd" clip-rule="evenodd" d="M13.4897 4.34592L21.8561 18.8611C21.9525 19.0288 22.0021 19.2181 21.9999 19.4101C21.9977 19.6021 21.9438 19.7903 21.8435 19.9559C21.7432 20.1215 21.6001 20.2588 21.4282 20.3542C21.2563 20.4497 21.0616 20.4999 20.8636 20.5H3.13707C2.93882 20.5 2.74401 20.4498 2.57196 20.3543C2.39992 20.2588 2.25663 20.1213 2.15631 19.9556C2.05598 19.7898 2.00212 19.6015 2.00006 19.4093C1.998 19.2171 2.04782 19.0278 2.14456 18.86L10.5121 4.34592C10.6602 4.08939 10.8762 3.87577 11.1377 3.72708C11.3993 3.57838 11.6971 3.5 12.0003 3.5C12.3036 3.5 12.6013 3.57838 12.8629 3.72708C13.1245 3.87577 13.3404 4.08939 13.4885 4.34592H13.4897ZM12.0003 7.82538C11.8232 7.82537 11.6482 7.86212 11.4869 7.93317C11.3257 8.00423 11.182 8.10793 11.0656 8.2373C10.9492 8.36668 10.8627 8.51872 10.8119 8.68321C10.7611 8.8477 10.7473 9.02083 10.7713 9.19093L11.3546 13.3416C11.3754 13.4933 11.4523 13.6326 11.5711 13.7334C11.6899 13.8343 11.8424 13.8899 12.0003 13.8899C12.1582 13.8899 12.3107 13.8343 12.4295 13.7334C12.5483 13.6326 12.6253 13.4933 12.6461 13.3416L13.2293 9.19093C13.2533 9.02083 13.2395 8.8477 13.1887 8.68321C13.138 8.51872 13.0515 8.36668 12.935 8.2373C12.8186 8.10793 12.6749 8.00423 12.5137 7.93317C12.3525 7.86212 12.1774 7.82537 12.0003 7.82538V7.82538ZM12.0003 17.3369C12.3395 17.3369 12.6649 17.2062 12.9047 16.9737C13.1446 16.7412 13.2793 16.4258 13.2793 16.0969C13.2793 15.7681 13.1446 15.4527 12.9047 15.2202C12.6649 14.9877 12.3395 14.857 12.0003 14.857C11.6611 14.857 11.3358 14.9877 11.0959 15.2202C10.8561 15.4527 10.7213 15.7681 10.7213 16.0969C10.7213 16.4258 10.8561 16.7412 11.0959 16.9737C11.3358 17.2062 11.6611 17.3369 12.0003 17.3369V17.3369Z" fill="currentColor"></path></svg></span></div><div class="ak-editor-panel__content" style="margin: 1px 0px; padding: 0px; flex: 1 0 0px; min-width: 0px;"><p data-renderer-start-pos="5001" style="margin: 0px; padding: 0px; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;">If the Gherkin language is not correctly formatted (i.e. fails Gherkin validation) in the BDD Steps field in the import file, the test will still be imported but the Gherkin will not be added. The import process will throw a list of warnings identifying which tests were imported without steps and these will need to be corrected manually in the test itself. Advise to double check the gherkin steps before completing the import to prevent extra unnecessary effort</p></div></div><p data-renderer-start-pos="5468" style="margin: 0.75rem 0px 0px; padding: 0px; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;"> </p></div></div></div></div></div><div id="comment-container" data-testid="comment-container" class="css-zlrw18 e3p9ckn0" style="margin: 0px; padding: 0px; position: absolute; width: 50px; left: 50px; top: -56px; pointer-events: none; max-height: 50px;"></div></div></div></div></div><div data-testid="view-page-labels-container" class="_19pkys9h _2hwx1wug _otyr1ylp _18u01wug _1bsb1osq _p12fukw8" style="margin: 5pc auto 40px; padding: 0px; max-width: 760px; width: 760px; color: rgb(9, 30, 66); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div style="margin: 0px; padding: 0px;"><div class=" css-1ww96kd-container" style="margin: 0px -10px; padding: 0px; pointer-events: all; position: relative; box-sizing: border-box; font-family: var(--ds-font-family-sans, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Roboto&quot;, &quot;Oxygen&quot;, &quot;Ubuntu&quot;, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif);"><span id="react-select-61-live-region" class="css-7pg0cj-a11yText" style="z-index: 9999; border: 0px; clip: rect(1px, 1px, 1px, 1px); height: 1px; width: 1px; position: absolute; overflow: hidden; padding: 0px; white-space: nowrap;"></span><span aria-live="assertive" aria-atomic="false" aria-relevant="additions text" class="css-7pg0cj-a11yText" style="z-index: 9999; border: 0px; clip: rect(1px, 1px, 1px, 1px); height: 1px; width: 1px; position: absolute; overflow: hidden; padding: 0px; white-space: nowrap;"></span><div class="labels__control css-zq4u9e-control" style="margin: 0px; padding: 0px; -webkit-box-align: center; align-items: center; cursor: default; display: flex; flex-wrap: wrap; -webkit-box-pack: justify; justify-content: space-between; min-height: 40px; position: relative; transition: background-color 200ms ease-in-out 0s, border-color 200ms ease-in-out 0s; background-color: var(--ds-surface, white); border-color: var(--ds-border-inverse, white); border-radius: var(--ds-radius-100, 3px); border-style: solid; border-width: var(--ds-width-100, 2px); box-shadow: none; box-sizing: border-box; outline: 0px !important;"><div class="labels__value-container labels__value-container--is-multi css-ux3zne" style="margin: 0px; padding: 4px; -webkit-box-align: center; align-items: center; display: flex; flex: 1 1 0%; flex-wrap: wrap; position: relative; overflow: hidden; box-sizing: border-box;"><div class="labels__input-container css-1qzgfx" data-value="" style="margin: 2px; padding: 2px 0px; visibility: visible; flex: 1 1 auto; display: inline-grid; grid-area: 1 / 1 / 2 / 3; grid-template-columns: 0px min-content; color: var(--ds-text, hsl(0, 0%, 20%)); box-sizing: border-box; max-width: 0px;"><input class="labels__input" autocapitalize="none" autocomplete="off" autocorrect="off" id="react-select-61-input" spellcheck="false" tabindex="0" type="text" aria-autocomplete="list" aria-expanded="false" aria-haspopup="true" aria-label="Add label" role="combobox" aria-describedby="react-select-61-placeholder" value="" style="font: inherit; width: 153.182px; color: inherit; background: 0px center; opacity: 1; grid-area: 1 / 2 / auto / auto; min-width: 2px; border: 0px; margin: 0px; outline: 0px; padding: 0px;"></div><div class="_syaz1fw9" style="margin: 0px; padding: 0px; color: var(--_1b5y5cj); --_1b5y5cj:var(--ds-text-subtle, #6B778C);"><div class="_1e0c1txw _4cvr1h6o" style="margin: 0px; padding: 0px; display: flex; align-items: center;"><span aria-hidden="true" class="css-snhnyn" style="display: inline-block; flex-shrink: 0; line-height: 1; --icon-primary-color:currentColor; --icon-secondary-color:var(--ds-surface, #FFFFFF);"><svg width="24" height="24" viewBox="0 0 24 24" role="presentation"><path d="M13 11V7a1 1 0 00-2 0v4H7a1 1 0 000 2h4v4a1 1 0 002 0v-4h4a1 1 0 000-2h-4z" fill="currentColor" fill-rule="evenodd"></path></svg></span><span>Add label</span></div></div></div><div class="labels__indicators css-t5ibhw" style="margin: 0px; padding: 0px 4px 0px 0px; -webkit-box-align: center; align-items: center; align-self: stretch; display: flex; flex-shrink: 0; box-sizing: border-box;"></div></div></div></div></div><div class="end-of-page-rec-wrapper" data-testid="end-page-rec-wrapper" style="margin: 0px; padding: 0px; color: rgb(9, 30, 66); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="_1e0c1txw _2lx21bp4 _1bah1h6o _n3tdgktf _19pk1wug _2hwx1wug _otyr1wug _18u01wug _1bsb1osq _p12fukw8" style="margin: auto; padding: 0px 0px 20px; max-width: 760px; display: flex; width: 760px; justify-content: center; flex-direction: column;"><div class="_syaz1fxt _1wyb1x4e _k48pni7l _1dyz44hb _vwz41fiz _19pk7vkz _1e0c1txw _1bah1yb4 _4cvr1h6o _n3tdftgi" style="margin: 1pc 0px 0px; padding: 0px 0px 8px; display: flex; justify-content: space-between; font-weight: 600; line-height: 1.14286; color: var(--ds-text,#172b4d); align-items: center; letter-spacing: -0.003em; font-size: 1em;"><div class="_1e0c1txw _4cvr1h6o _zulp1y44 _u5f3ftgi" style="margin: 0px; padding: 0px 8px 0px 0px; display: flex; align-items: center; gap: 4px;"><br class="Apple-interchange-newline">Importing tests from CSV


Created by [mark.gamble](https://racingpost.atlassian.net/wiki/people/60537599311e270068e1097d?ref=confluence&src=profilecard)
Last updated: [Aug 22, 22](https://racingpost.atlassian.net/wiki/pages/diffpagesbyversion.action?pageId=3269165059&selectedPageVersions=10&selectedPageVersions=11)4 min read
16 people viewed
Zephyr scale supports the importing of testcases from csv files. This enables us to create lots of test cases in a single location and then import them all at once. This reduces the manual clicks and effort required that might be needed to create many test cases via the create Tests form.

Template
To create an importer for test cases open and save the following Template (XLSX) file

https://docs.google.com/spreadsheets/d/14y_bc7Wy6WANkxUe1CZR_4G8UVlw59zi/edit?usp=sharing&ouid=113762480225117696656&rtpof=true&sd=true - Connect your Google account 

open the template above Select File / Create Copy

give the copy a sensible name (e.g. Accounts Tests import.xlsx)

Template Fields
As you will see there are a number of columns that match various fields in the create test case form.

Field

Description

Example

Project area

Specific workstream of the project the test is related to

Janus App

PicksWise Web

Feature Area

Functional area of the App - needs to match the defined structure here [Test case folder structure and naming conventions](https://racingpost.atlassian.net/wiki/spaces/QA/pages/3242721293) 

Navigation

Admin

Betlslip

 

User Story ID

Jira Key for the User story the test will cover 

JP-5958

AFF-1011

User Story

User story Title

Ability to search horse name and show results

Folder (auto generated)

Sets the location at which the test will be created in the Zephyr scale tests structure, the data in this fields is generated automatically from the previous fields and should never be edited manually

N/A

User Story Definition

The User story as defined in the Jira Ticket

As a Product owner
I want to provide an ability for the user to search for any Horse Profile on Racing Post App
So that they can quickly view the Horse profile from the Home and Racing Index screen

Scenario Title

Scenario Title (as it would be in a feature file) - These MUST be unique per Row

The user selects the search icon

Background

Preconditional steps 

Given I am Logged in to a bookmaker

And I have a valid account Balance

Test Script (BDD)

Test Steps to be followed:

You can include Exaples tables and data tables here in the same format you would in the create test form or Feature file

Given the user is navigated to <screen>
When the user views the top navigation section on this <screen>
Then they will see the search icon as per the following designs
Examples:
|screen|
|Home|
|Index|

Automation Tags

indicator as to what test suite(s) this test is to be used in - guidance here : [Automation Tagging Strategy](https://racingpost.atlassian.net/wiki/spaces/QA/pages/822935688)

@SMOKE

@INT_GREEN

@Manual

Status

Initial status of the test on import - Standard is to import as Draft, but if known others can be used too, options are defined in the [Test Statuses](https://racingpost.atlassian.net/wiki/spaces/QA/pages/3227942924/Base+Configuration#Statuses) section of the Base configuration documentation.

Draft

Ready

Automation Candidate

Manual

Priority

The importance of the test as defined here (TBD)

Urgent

High 

Medium

Low

labels

Searchable identifiers to improve ability to search / filter tests when creating test cycles or executing tests. Does not like spaces so keep to single words or replace spaces with '-'

 

Approved

Boolean value that Indicates test has been reviewed. Should only be true for tests not in Draft state 

True

Demo
The video below shows this being done as an example in Excel


Creating an Zephyr Scale import file
 

Once all the test information is entered, make sure the file is saved as a CSV formatted file, save the file locally, giving it a name that's clear to understand and easy to find when you need it.

If you are using Google Docs, the select File -/- Download as and select 'comma separated values (.csv) from, the down load options. This will automatically create a csv version of the file on your local machine

Final Output
Below is what the final csv file from the above video looks like

Import the File
Once you have a fully populated csv file you can import it directly to zephyr scale to add all the tests

To do this

Open relevant Jira project

Select Zephyr Scale

Select Test Cases

Select the More Button 

Select 'Import from File

Follow the flow as per the Wizard (See  Demo video) - this uses the demo-output CSV file from above

Unfortunately the quality of the demo video has not turned out as good as I would like so for clarity here are the Data mappings for when they are requested in the wizard

CSV Field

Zephyr Scale Field

Project Area

None

Feature Area

None

User Story ID

Coverage (Issues)

User Story

None

Folder (Auto Generated)

Folder

User Story Definition

Objective

Scenario

Name

Background

Precondition

Test Script (BDD)

Test Script (BDD)

Automation Tags

Automation Tags

Status

Status

Priority

Priority

Labels

Labels

Approved

Approved

It is sensible to create a temp folder in scale to complete the first few imports into so if there are a lot of errors the imported tests can be easily found and either fixed in situ  / archived and re-imported. Once import is successful then the tests can be moved to the correct location in the test case structure.

If the Gherkin language is not correctly formatted (i.e. fails Gherkin validation) in the BDD Steps field in the import file, the test will still be imported but the Gherkin will not be added. The import process will throw a list of warnings identifying which tests were imported without steps and these will need to be corrected manually in the test itself. Advise to double check the gherkin steps before completing the import to prevent extra unnecessary effort

 Reviewing new test cases


Created by [mark.gamble](https://racingpost.atlassian.net/wiki/people/60537599311e270068e1097d?ref=confluence&src=profilecard)
Last updated: [Aug 02, 22](https://racingpost.atlassian.net/wiki/pages/diffpagesbyversion.action?pageId=3272310826&selectedPageVersions=6&selectedPageVersions=7)2 min read
9 people viewed
Currently Zephyr scale does not have a concept of a formal work flow so we have introduced two fields that can be added to the test case form to show that a test case has been reviewed and is ready to be executed / reviewed for suitability for automation.

Peer Reviewed by: User picker Drop down populated from Jira user list

SDET Reviewed by: User Picker Drop down populated from Jira User list

Approved: Check to signify the test is acceptable and ready for addition to a test cycle


We should not have any tests in any other state than draft without the reviewed by  / approved flag set, SDET Review is Optional at this point

Review Steps
Create / import Test Cases - Status Draft

Set Reviewed by field to reviewer (e.g. Mark Gamble): Once a reviewer is selected then the creator/reviewer need to alert the relevant person that a review has been requested as these fields are not linked to any notifications

Reviewer picks up Tests assigned via the reviewed by field

Reviewer opens related Story (via the Traceability tab)

Reviewer evaluates all linked tests for coverage

Reviewer evaluates individual tests against the following criteria 

Mandatory content : Have all mandatory fields been included as a minimum ([Details Tab](https://racingpost.atlassian.net/wiki/spaces/QA/pages/3268345896) )

Accuracy of steps: Test is accurately translated from the acceptance criteria

Coverage of functionality: Does the test cover the entirety of the functionality outlined (e.g Data, variations, Examples table etc)

Language: are the correct terms, tense and pronoun are used as per [Test Script guidance](https://racingpost.atlassian.net/wiki/spaces/QA/pages/3268575253/Test+Script+Tab#Test-Script)

Correct use of steps: The test steps are clear, consistent, common as per [Test Script guidance](https://racingpost.atlassian.net/wiki/spaces/QA/pages/3268575253/Test+Script+Tab#Test-Script)

Set SDET Review - If further input is needed then the creator / reviewer of the test case can set the SDET review field.  

Once an SDET is selected then the creator/reviewer needs to alert the relevant SDET that a review has been requested as these fields are not linked to any notifications. 

8. Approvals

Approve: Reviewer happy that all criteria are met

Set approved flag

Set status to Ready

Not Approve : Reviewer identifies issues to be resolved

Adds Comment to Comments tab clearly identifying issues

Does not change status

Alerts creator of test that there is work to be done (Slack channel?)

OPTIONAL: review session call

 


 

Add label

Be the first to add a reaction



Write a comment…
Add label














New test case using the form


Created by [mark.gamble](https://racingpost.atlassian.net/wiki/people/60537599311e270068e1097d?ref=confluence&src=profilecard)
Last updated: [Jul 20, 22](https://racingpost.atlassian.net/wiki/pages/diffpagesbyversion.action?pageId=3268182020&selectedPageVersions=6&selectedPageVersions=7)2 min read
13 people viewed

Default Create Test Case view
 

Zephyr scale has an in built standard Create Test case form that can be accessed in two ways 

Selecting the Add Test Case button directly in zephyr scale itself.


Selecting the ‘Create Test Case’ button directly from the Jira User Story you wish to create a test for. 


To view the ‘Create Test Case’ button on a User Story, Scale needs to be enabled on the Story, this is done by selecting the ‘Zephyr Scale CTA’ on the user Story itself , This can be found directly under the Story title.

 

Both methods open the same test case form, Using the second option directly from the Jira Story will automatically generate the traceability link.

The form itself contains a number of tabs that are available to us when creating a New Testcase; the tab will always open in the Details Tab by default

[Details Tab](https://racingpost.atlassian.net/wiki/spaces/QA/pages/3268345896) 

[Test Script Tab](https://racingpost.atlassian.net/wiki/spaces/QA/pages/3268575253) 

[Traceability Tab](https://racingpost.atlassian.net/wiki/spaces/QA/pages/3269394465) 

[Attachments Tab](https://racingpost.atlassian.net/wiki/spaces/QA/pages/3269132310) 

[Comments Tab](https://racingpost.atlassian.net/wiki/spaces/QA/pages/3269328909) 

There are also a number of Tabs that are not needed during the creation procces

Execution Tab: Shows The execution history of the test you are looking at it. This includes, last run, last result, related test cycles etc.

History Tab: this shows the Edit / update history of the test you are looking at

Make sure you save frequently as Zephyr scale doesn’t always warn you of unsaved data when you navigate away from the form

Add label

Be the first to add a reaction



Write a comment…





<div data-testid="title-wrapper" style="margin: 0px; padding: 0px; color: rgb(9, 30, 66); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div data-test-id="page-content-header" data-testid="page-content-header" class="css-qrgfm0 e1vqopgf0" style="margin: 0px auto; padding: 0px; display: block; box-sizing: border-box; min-height: 120px; width: 760px; max-width: 760px; word-break: break-word; overflow-wrap: break-word; background-image: none; background-size: auto; background-color: var(--ds-surface, #FFFFFF); border-radius: 0px;"><h1 id="title-text" data-test-id="title-text" data-testid="title-text" class="css-1jlj55p e1vqopgf1" style="margin: 0px; padding: 5px 0px 0px; font-size: 28px; font-style: inherit; line-height: 1.25; color: var(--ds-text, #172b4d); font-weight: normal; letter-spacing: -0.01em; text-transform: none; word-break: break-word; overflow-wrap: break-word; min-height: 35px; cursor: pointer; display: flex;">Details Tab</h1><div class="_1wyb1crf _syaz1fw9 _vwz4bs82 _19pkgktf _2hwxidpf _otyrgktf _18u0idpf _1e0c1txw page-metadata-modification-info" data-test-id="page-main-div" style="margin: 20px 0px; padding: 0px; display: flex; font-size: 9pt; line-height: 1.5; color: var(--_1b5y5cj); --_1b5y5cj:var(--ds-text-subtle, #6B778C);"><div class="_19pk1l7b" style="margin: 3px 0px 0px; padding: 0px;"><ul aria-label="avatar group" class="css-1n6q81t" style="margin-top: 0px; margin-right: 8px; margin-bottom: ; margin-left: ; padding: var(--ds-space-0, 0px); display: flex; line-height: 1; list-style-type: none !important;"><li class="css-1rr4y08" style="margin-top: ; margin-bottom: ; margin-left: ; margin-right: -8px;"><div role="presentation" style="margin: 0px; padding: 0px;"><span aria-expanded="false" aria-haspopup="true" role="" tabindex="0"><button data-testid="avatarWrapperTestId" class="css-1w9tv18 e1wyqlt60" style="font-family: inherit; cursor: pointer; background-color: transparent; border-width: 0px; padding: 0px;"><div style="margin: 0px; padding: 0px; display: inline-block; position: relative; outline: 0px;"><span class="css-toxrcg" style="height: 32px; width: 32px; -webkit-box-align: stretch; align-items: stretch; background-color: var(--ds-surface-overlay, #FFFFFF); border-radius: 50%; box-sizing: content-box; cursor: inherit; display: flex; flex-direction: column; -webkit-box-pack: center; justify-content: center; outline: none; overflow: hidden; position: static; transform: translateZ(0px); transition: transform 200ms ease 0s, opacity 200ms ease 0s; box-shadow: 0 0 0 2px var(--ds-surface-overlay, #FFFFFF); border: none; margin: var(--ds-space-025, 2px); padding: var(--ds-space-0, 0px); font-size: inherit; font-family: inherit;"><img src="https://racingpost.atlassian.net/wiki/aa-avatar/60537599311e270068e1097d" alt="" class="css-13ep12v" style="margin: 0px; padding: 0px; border: 0px; display: flex; width: 31.9957px; height: 31.9957px; flex: 1 1 100%; border-radius: 50%;"></span></div></button></span></div></li></ul></div><div class="_19pkidpf _2hwxidpf _otyridpf _18u019bv _1bsb1osq _59381r31 _yha2glyw _1nmznqa1 _43ds1thb _p03c1u8g _oavv1u8g _oxk41u8g _1cay1u8g _7hxb1r31 _9m7f1r31 _rfqo1r31 _qfs11r31 _15zv8stv _w7sw8stv _1bgk8stv _s41o8stv _1xvinqa1 _15a9nqa1 _1t0pnqa1 _1k6pnqa1" style="margin: 0px 0px 0px 10px; padding: 0px; width: 714.013px; --_f13nei:var(--ds-link, #6B778C); --_3s5f1m:var(--ds-link-pressed, #6B778C);"><div class="_1e0c1ule _m31q1r31 _5xsmglyw _u1kenqa1 _7qx01thb _p03c1u8g _oavv1u8g _oxk41u8g _1cay1u8g _7hxb1r31 _9m7f1r31 _rfqo1r31 _qfs11r31 _15zv8stv _w7sw8stv _1bgk8stv _s41o8stv _1xvinqa1 _15a9nqa1 _1t0pnqa1 _1k6pnqa1" style="margin: 0px; padding: 0px; display: block; --_f13nei:var(--ds-link, #6B778C); --_3s5f1m:var(--ds-link-pressed, #6B778C);"><span>Created by<span> </span><span aria-expanded="false" aria-haspopup="true" role="" tabindex="0"><a href="https://racingpost.atlassian.net/wiki/people/60537599311e270068e1097d?ref=confluence&amp;src=profilecard" target="_blank" rel="noreferrer" style="color: var(--_f13nei); text-decoration: none solid currentcolor;">mark.gamble</a></span></span></div><div style="margin: 0px; padding: 0px;"><div data-test-id="page-last-modified" class="_1e0c1o8l _299m1dk0" style="margin: 0px; padding: 0px; display: inline-block;"><span>Last updated:<span> </span><a href="https://racingpost.atlassian.net/wiki/pages/diffpagesbyversion.action?pageId=3268345896&amp;selectedPageVersions=2&amp;selectedPageVersions=3" style="color: var(--_f13nei); text-decoration: none solid currentcolor;">Jul 21, 22</a></span></div><span class="css-frae37 evl2q7h0" style="margin-right: 5px; padding-left: 3px; color: var(--ds-text-subtlest,--ds-text-subtlest);"><span role="presentation"><span>2 min read</span></span></span><span aria-haspopup="true"><span data-testid="analytics-byline" class="css-11nevcc" style="display: inline-block; color: var(--ds-text-subtle, #6B778C); font-weight: 400; margin-right: 5px; padding-left: 3px;"><button class="css-1oa71x" type="button" tabindex="0" style="font-family: inherit; -webkit-box-align: baseline; align-items: baseline; border-width: 0px; border-radius: 3px; box-sizing: border-box; display: inline-flex; font-size: inherit; font-style: normal; font-weight: unset; max-width: 100%; position: relative; text-align: center; text-decoration: none; transition: background 0.1s ease-out 0s, box-shadow 0.15s cubic-bezier(0.47, 0.03, 0.49, 1.38) 0s; white-space: nowrap; background: var(--ds-background-neutral-subtle, none); cursor: pointer; height: auto; line-height: inherit; padding: 0px; vertical-align: baseline; width: auto; -webkit-box-pack: center; justify-content: center; color: var(--ds-text-subtle, #6B778C) !important;"><span class="css-1gd7hga" style="opacity: 1; transition: opacity 0.3s ease 0s; margin: 0px; -webkit-box-flex: 1; flex-grow: 1; flex-shrink: 1; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;"><span class="css-17jbbt5" style="margin-right: 4px; vertical-align: middle;"><span aria-hidden="true" class="css-1wits42" style="display: inline-block; flex-shrink: 0; line-height: 1; width: 16px; height: 16px; --icon-primary-color:currentColor; --icon-secondary-color:var(--ds-surface, #FFFFFF);"><svg width="24" height="24" viewBox="0 0 24 24" role="presentation"><g fill="currentColor"><path d="M21 17H4.995C4.448 17 4 16.548 4 15.991V6a1 1 0 10-2 0v9.991A3.004 3.004 0 004.995 19H21a1 1 0 000-2zm-3-8v3a1 1 0 002 0V8a1 1 0 00-1-1h-4a1 1 0 000 2h3z"></path><path d="M13.293 13.707a1 1 0 001.414 0l4-4a1 1 0 10-1.414-1.414L14 11.586l-2.293-2.293a1 1 0 00-1.414 0l-4 4a1 1 0 001.414 1.414L11 11.414l2.293 2.293z"></path></g></svg></span></span><span>12 people viewed</span></span></button></span></span><span data-webitem-location="system.content.byline"></span></div></div></div></div></div><div style="margin: 0px; padding: 0px; color: rgb(9, 30, 66); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div id="content" data-inline-comments-target="true" data-testid="page-content-only" class="highlighter-context page view" style="margin: 0px; padding: 0px; box-sizing: border-box; clear: none !important; position: static !important;"><div class="_1bsb1osq _19pkidpf _2hwx1wug _otyridpf _18u01wug" style="margin: 0px auto; padding: 0px; width: 1150.91px;"><div style="margin: 0px; padding: 0px;"><div data-testid="pageContentRendererTestId" id="main-content" class="wiki-content css-q12xh8 e4p5jys0" data-test-appearance="full-page" style="margin: 0px; padding: 0px;"><div class="renderer-overrides" style="margin: 0px; padding: 0px;"><div class="ak-renderer-wrapper css-2c6ch1" style="margin: 0px; padding: 0px; position: relative; width: 1150.91px;"><div style="margin: 0px; padding: 0px; display: block; width: 1150.91px; position: absolute;"></div><div class="css-nxqsc4" style="margin: 0px auto; padding: 0px 32px; font-size: 16px; line-height: 1.5rem; color: var(--ds-text, #172B4D); max-width: 760px; overflow-wrap: break-word; white-space: pre-wrap;"><div class="ak-renderer-document" style="margin: 0px; padding: 0px;"><div data-layout="center" data-node-type="mediaSingle" class="rich-media-item mediaSingleView-content-wrap image-center css-1mzi1es" style="margin: 24px auto; padding: 0px; width: 760px; max-width: 100%; float: none; transition: width 100ms ease-in 0s; clear: both;"><div class="css-1dvhd6t" style="margin: 0px; padding: 0px; position: relative;"><div data-context-id="3268345896" data-type="file" data-node-type="media" data-width="1453" data-height="660" data-id="9d0fdda9-57bb-42e5-a438-c85402cc5f42" data-collection="contentId-3268345896" data-file-name="image-20220720-104713.png" data-file-size="57419" data-file-mime-type="image/png" data-alt="" style="margin: 0px; padding: 0px; position: static !important; height: 0px; width: 760px;"><div id="newFileExperienceWrapper" class="new-file-experience-wrapper css-8f1krq" data-testid="media-card-view" style="margin: 0px; padding: 0px; transition: all 0.3s ease 0s; box-sizing: border-box; position: absolute; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; width: 1151px; max-width: 100%; height: 345.213px; max-height: 100%; border-radius: 3px; cursor: pointer; font-size: 14px; line-height: 22px;"><div class="media-file-card-view css-1yn77bd" data-testid="media-file-card-view" data-test-status="complete" data-test-media-name="image-20220720-081214.png" data-test-progress="1" style="margin: 0px; padding: 0px; display: flex; position: relative; max-width: 100%; width: 760px; height: 345.213px; max-height: 100%; overflow: hidden; border-radius: 3px; box-sizing: border-box;"><img data-testid="media-image" draggable="false" alt="" src="blob:https://racingpost.atlassian.net/9e9b2978-207e-4145-8048-c9047d509462#media-blob-url=true&amp;id=9d0fdda9-57bb-42e5-a438-c85402cc5f42&amp;collection=contentId-3268345896&amp;contextId=3268345896&amp;height=660&amp;width=1453&amp;alt=" style="margin: 0px; padding: 0px; border: 0px; box-sizing: border-box; position: absolute; left: 380px; top: 172.607px; object-fit: contain; image-orientation: none; transform: translate(-50%, -50%); height: 345.213px;"></div></div></div></div></div><p data-renderer-start-pos="4" style="margin: 0.75rem 0px 0px; padding: 0px; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;">This is the form tab that contains the general test information. Some of the information must be considered mandatory and has an equivalent entry in a feature file . </p><div class="css-11fxw0k" style="margin: 0px; padding: 0px; left: -163.5px; position: relative; clear: both;"></div><div class="pm-table-container right-shadow with-shadow-observer" data-layout="full-width" style="margin: 0px auto 16px; padding: 0px; position: relative; box-sizing: border-box; clear: both; z-index: 0; transition: all 0.1s linear 0s; display: flex; width: 1087px; left: -163.5px;"><div class="pm-table-wrapper" style="margin: 0px; padding: 0px; overflow-x: auto; display: flex;"><div class="sentinel-left" style="margin: 0px; padding: 0px; height: calc(100% - 24px); width: 0px; min-width: 0px;"></div>

Label | Description | Feature File equivalent | Mandatory | Example
-- | -- | -- | -- | --
Name | This is the Summary of the test as derived from the A/C scenario the test is related to . | Scenario: | YES | Changing the ‘Odds shown’ to a new bookmaker (not logged-in)
Objective | This is the Story Definition of the over all test case that is being tested by this scenariothis doesn’t have a scenario specific equivalent but is the overall story definition | Feature Description | YES | As a DIU StakeholderI want the ‘Bet Basket Created’ event triggered in Segment & Firebase off the correct eventsSo that we can track the number of unique betslips created on the Janus applications
Precondition | Any common set up steps needed to ensure the app/data is in the right place for the test to be executed - Use Gherkin format | Background: | NO | Given I have logged into a Bookmaker accountAnd I have added ONE selection to the betslip
Status | The status of the test as defined in the Test Statuses section of the Base configuration. Default is Draft | N/A | YES | N/A
Priority | The importance of the test as defined here (TBD) | N/A | YES | N/A
Component | Identifies the specific component a test is related to. List is populated directly from the Jira Project component list - this is a single select list, so pick best match if test covers more than one component | N/A | NO | WebAppCommon
Owner | Person that wrote the test (this is not always who executes the test) and may be the best person to contact if clarification is needed - List is populated directly from Jira User listThis field will not get populated during an import, but information can be found on owner from History Tab | N/A | YES | Mark Gamble
Estimated Time | This define how long it is estimated to execute this test - We do not use this field but it cannot be hidden | N/A | NO | N/A
Folder | The location the test will live in the testing structure. This is defined here: Base Folder Structure - This is populated directly from the Zephyr Folders | no direct feature file entry but as per guidance will match the automation framework structure | YES | /Mobile/Features/Navigation/JP-4018-navigation-betslip-hide-bookmaker-balance-when-bookmaker-is-not-selected
Labels | Searchable identifiers to improve ability to search / filter tests when creating test cycles or executing tests. Does not like spaces do keep to single words or replace spaces with '-' | N/A | NO | BetslipNavigation Horse-profile
Automation Tags | indicator as to what test suite(s) this test is to be used in - guidance here :  https://racingpost.atlassian.net/wiki/spaces/QA/pages/822935688 | TAGS | NO | @BAT @SMOKE @INT_GREEN @TABLET @MOBILE @DESKTOP
Original Issue Key (Squad Import) | This field is specific to Affiliates project only and is a reference back to the key of the test before it was imported to Scale as part of the affiliates migration to the shared Jira instance - This was populated automatically during import | N?A | NO | N/A

<div class="sentinel-right" style="margin: 0px; padding: 0px; height: calc(100% - 24px); width: 0px; min-width: 0px;"></div></div></div></div></div></div></div></div><div id="comment-container" data-testid="comment-container" class="css-3eb8x4 e3p9ckn0" style="margin: 0px; padding: 0px; position: absolute; width: 50px; left: 1005px; top: 215.989px; pointer-events: none; max-height: 50px;"></div></div></div></div></div><div data-testid="view-page-labels-container" class="_19pkys9h _2hwx1wug _otyr1ylp _18u01wug _1bsb1osq _p12fukw8" style="margin: 5pc auto 40px; padding: 0px; max-width: 760px; width: 760px; color: rgb(9, 30, 66); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div style="margin: 0px; padding: 0px;"><div class=" css-1ww96kd-container" style="margin: 0px -10px; padding: 0px; pointer-events: all; position: relative; box-sizing: border-box; font-family: var(--ds-font-family-sans, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Roboto&quot;, &quot;Oxygen&quot;, &quot;Ubuntu&quot;, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif);"><span id="react-select-51-live-region" class="css-7pg0cj-a11yText" style="z-index: 9999; border: 0px; clip: rect(1px, 1px, 1px, 1px); height: 1px; width: 1px; position: absolute; overflow: hidden; padding: 0px; white-space: nowrap;"></span><span aria-live="assertive" aria-atomic="false" aria-relevant="additions text" class="css-7pg0cj-a11yText" style="z-index: 9999; border: 0px; clip: rect(1px, 1px, 1px, 1px); height: 1px; width: 1px; position: absolute; overflow: hidden; padding: 0px; white-space: nowrap;"></span><div class="labels__control css-zq4u9e-control" style="margin: 0px; padding: 0px; -webkit-box-align: center; align-items: center; cursor: default; display: flex; flex-wrap: wrap; -webkit-box-pack: justify; justify-content: space-between; min-height: 40px; position: relative; transition: background-color 200ms ease-in-out 0s, border-color 200ms ease-in-out 0s; background-color: var(--ds-surface, white); border-color: var(--ds-border-inverse, white); border-radius: var(--ds-radius-100, 3px); border-style: solid; border-width: var(--ds-width-100, 2px); box-shadow: none; box-sizing: border-box; outline: 0px !important;"><div class="labels__value-container labels__value-container--is-multi css-ux3zne" style="margin: 0px; padding: 4px; -webkit-box-align: center; align-items: center; display: flex; flex: 1 1 0%; flex-wrap: wrap; position: relative; overflow: hidden; box-sizing: border-box;"><div class="labels__input-container css-1qzgfx" data-value="" style="margin: 2px; padding: 2px 0px; visibility: visible; flex: 1 1 auto; display: inline-grid; grid-area: 1 / 1 / 2 / 3; grid-template-columns: 0px min-content; color: var(--ds-text, hsl(0, 0%, 20%)); box-sizing: border-box; max-width: 0px;"><input class="labels__input" autocapitalize="none" autocomplete="off" autocorrect="off" id="react-select-51-input" spellcheck="false" tabindex="0" type="text" aria-autocomplete="list" aria-expanded="false" aria-haspopup="true" aria-label="Add label" role="combobox" aria-describedby="react-select-51-placeholder" value="" style="font: inherit; width: 153.182px; color: inherit; background: 0px center; opacity: 1; grid-area: 1 / 2 / auto / auto; min-width: 2px; border: 0px; margin: 0px; outline: 0px; padding: 0px;"></div><div class="_syaz1fw9" style="margin: 0px; padding: 0px; color: var(--_1b5y5cj); --_1b5y5cj:var(--ds-text-subtle, #6B778C);"><div class="_1e0c1txw _4cvr1h6o" style="margin: 0px; padding: 0px; display: flex; align-items: center;"><span aria-hidden="true" class="css-snhnyn" style="display: inline-block; flex-shrink: 0; line-height: 1; --icon-primary-color:currentColor; --icon-secondary-color:var(--ds-surface, #FFFFFF);"><svg width="24" height="24" viewBox="0 0 24 24" role="presentation"><path d="M13 11V7a1 1 0 00-2 0v4H7a1 1 0 000 2h4v4a1 1 0 002 0v-4h4a1 1 0 000-2h-4z" fill="currentColor" fill-rule="evenodd"></path></svg></span><span>Add label</span></div></div></div><div class="labels__indicators css-t5ibhw" style="margin: 0px; padding: 0px 4px 0px 0px; -webkit-box-align: center; align-items: center; align-self: stretch; display: flex; flex-shrink: 0; box-sizing: border-box;"></div></div></div></div></div><div id="view-page-reactions-container" data-test-id="view-page-reactions-container" class="_1e0c1txw _4cvr1y6m _1bah1yb4 _ca0qgktf _u5f3idpf _n3tdgktf _19bvidpf _11rm1hrf _n7zlf0bt _1bsb1osq _1p4q1ssb _1l0tx19p _3u9vusic _1aor1o8l _1reoewfl _18m9ewfl _p12fn7od _19pkn7od _2hwxn7od _otyrn7od _18u0n7od" style="margin: unset; padding: 20px 0px; max-width: unset; display: flex; width: 1150.91px; justify-content: space-between; align-items: flex-start; overflow: visible; clear: both; border-bottom: 1px solid var(--_1khsbgs); color: rgb(9, 30, 66); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; --_1khsbgs:var(--ds-border, #DFE1E6);"><div id="reactions-container-page-3268345896" data-testid="reactions-container" class="css-1g8ghyv e1mxqiaj1" style="margin: 4px 20px 0px 0px; padding: 0px; display: flex; flex-direction: column; align-items: flex-start;"><div style="margin: 0px; padding: 0px; display: flex; align-items: center; font-size: 12px; color: var(--ds-text-subtle, #6B778C);"><div data-testid="render-reactions" class="css-mj4mk4" style="margin: -4px 0px 0px; padding: 0px; display: flex; flex-wrap: wrap; position: relative; -webkit-box-align: center; align-items: center; border-radius: 15px;"><div class="   css-myoymp" data-testid="reactionPicker-testid" style="margin: 4px 0px 0px; padding: 0px; vertical-align: middle; display: inline-block;"><div data-testid="render-tooltip-trigger--container" role="presentation" style="margin: 0px; padding: 0px;"><button aria-disabled="false" aria-expanded="false" aria-controls="emoji-picker" class="css-1yj2ci1" data-testid="render-trigger-button" type="button" tabindex="0" style="font-family: inherit; box-sizing: border-box; font-size: inherit; font-style: normal; font-weight: 500; max-width: 100%; position: relative; text-align: center; text-decoration: none; transition: background 0.1s ease-out 0s, box-shadow 0.15s cubic-bezier(0.47, 0.03, 0.49, 1.38) 0s; white-space: nowrap; background: var(--ds-background-neutral-subtle, none); cursor: pointer; vertical-align: baseline; width: auto; min-width: 32px; height: 24px; padding: 0px; border: 1px solid var(--ds-border, #DFE1E6); border-radius: 20px; display: flex; -webkit-box-pack: center; justify-content: center; -webkit-box-align: center; align-items: center; line-height: 16px; color: var(--ds-text, #42526E) !important; overflow: hidden;"><span class="css-l2xrfb" style="opacity: 1; transition: opacity 0.3s ease 0s; display: flex; margin: 0px; -webkit-box-flex: 0; flex-grow: 0; flex-shrink: 0; align-self: center; font-size: 0px; line-height: 0; user-select: none;"><span role="img" aria-label="Add reaction" class="css-1wits42" style="display: inline-block; flex-shrink: 0; line-height: 1; width: 16px; height: 16px; --icon-primary-color:currentColor; --icon-secondary-color:var(--ds-surface, #FFFFFF);"><svg width="24" height="24" viewBox="0 0 24 24" role="presentation"><path d="M8.049 14.197c-.166-.476.103-.991.602-1.15.5-.159 1.039.098 1.205.575.06.174.225.487.495.796.426.488.955.764 1.649.764.693 0 1.223-.276 1.65-.764.27-.31.433-.622.494-.796.166-.476.706-.734 1.204-.575.5.159.77.673.603 1.15-.13.371-.395.876-.839 1.385C14.348 16.458 13.306 17 12 17s-2.348-.542-3.112-1.418a4.382 4.382 0 01-.839-1.385zM9.5 11a1.5 1.5 0 110-3 1.5 1.5 0 010 3zm5 0a1.5 1.5 0 110-3 1.5 1.5 0 010 3zM19 5h1a1 1 0 010 2h-1v1a1 1 0 01-2 0V7h-1a1 1 0 010-2h1V4a1 1 0 012 0v1zm-5-1.777V5.29A7 7 0 1018.71 10h2.067A9 9 0 1114 3.223z" fill="currentColor"></path></svg></span></span></button></div></div></div><div class="css-15fzge e1mxqiaj6" style="margin: 0px 0px 0px 4px; padding: 0px;"><span>Be the first to add a reaction</span></div></div></div></div><div data-testid="page-comment-wrapper" class="page-comment-wrapper" style="margin: 0px; padding: 0px; color: rgb(9, 30, 66); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="_19pkgktf _1bsb1osq" style="margin: 20px 0px 0px; padding: 0px; width: 1150.91px;"><div class="_1e0c1txw _i0dl1osq _otyr1v6z" style="margin: 0px 0px 7px; padding: 0px; flex-basis: 100%; display: flex;"><br class="Apple-interchange-newline">Details Tab


Created by [mark.gamble](https://racingpost.atlassian.net/wiki/people/60537599311e270068e1097d?ref=confluence&src=profilecard)
Last updated: [Jul 21, 22](https://racingpost.atlassian.net/wiki/pages/diffpagesbyversion.action?pageId=3268345896&selectedPageVersions=2&selectedPageVersions=3)2 min read
12 people viewed

This is the form tab that contains the general test information. Some of the information must be considered mandatory and has an equivalent entry in a feature file . 

Label

Description

Feature File equivalent

Mandatory

Example

Name

This is the Summary of the test as derived from the A/C scenario the test is related to .

Scenario:

YES

Changing the ‘Odds shown’ to a new bookmaker (not logged-in)

Objective

This is the Story Definition of the over all test case that is being tested by this scenario

this doesn’t have a scenario specific equivalent but is the overall story definition

Feature Description

YES

As a DIU Stakeholder
I want the ‘Bet Basket Created’ event triggered in Segment & Firebase off the correct events
So that we can track the number of unique betslips created on the Janus applications

Precondition

Any common set up steps needed to ensure the app/data is in the right place for the test to be executed - Use Gherkin format

Background:

NO

Given I have logged into a Bookmaker account

And I have added ONE selection to the betslip

Status

The status of the test as defined in the [Test Statuses](https://racingpost.atlassian.net/wiki/spaces/QA/pages/3227942924/Base+Configuration#Statuses) section of the Base configuration. Default is Draft

N/A

YES

N/A

Priority

The importance of the test as defined here (TBD)

N/A

YES

N/A

Component

Identifies the specific component a test is related to. List is populated directly from the Jira Project component list - this is a single select list, so pick best match if test covers more than one component

N/A

NO

Web

App

Common

Owner

Person that wrote the test (this is not always who executes the test) and may be the best person to contact if clarification is needed - List is populated directly from Jira User list

This field will not get populated during an import, but information can be found on owner from History Tab

N/A

YES 

Mark Gamble

Estimated Time

This define how long it is estimated to execute this test - We do not use this field but it cannot be hidden

N/A

NO

N/A

Folder

The location the test will live in the testing structure. This is defined here: [Base Folder Structure](https://racingpost.atlassian.net/wiki/spaces/QA/pages/3242721293/Test+case+folder+structure+and+nomenclature#Base-Folder-Structure) - This is populated directly from the Zephyr Folders

no direct feature file entry but as per guidance will match the automation framework structure

YES

/Mobile/Features/Navigation/JP-4018-navigation-betslip-hide-bookmaker-balance-when-bookmaker-is-not-selected

Labels

Searchable identifiers to improve ability to search / filter tests when creating test cycles or executing tests. Does not like spaces do keep to single words or replace spaces with '-'

N/A

NO

Betslip

Navigation 

Horse-profile

Automation Tags

indicator as to what test suite(s) this test is to be used in - guidance here :  https://racingpost.atlassian.net/wiki/spaces/QA/pages/822935688 

TAGS

NO

@BAT @SMOKE @INT_GREEN @TABLET @MOBILE @DESKTOP

Original Issue Key (Squad Import)

This field is specific to Affiliates project only and is a reference back to the key of the test before it was imported to Scale as part of the affiliates migration to the shared Jira instance - This was populated automatically during import 

N?A

NO

N/A

Add label

Be the first to add a reaction
