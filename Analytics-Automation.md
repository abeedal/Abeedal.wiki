Analytics Automation


Steps to set up, trigger events on an emulator in BrowserStack and track blocked event in Segment and Snowflake.

What is Segment?
A Customer Data Platform (CDP) that simplifies collecting and using data from users of your apps, websites, etc.

Segment generates messages about what’s happening in your site or app (called ‘Source[s](https://segment.com/docs/connections/destinations)’), then translates the content of those messages into different formats for use by other tools (called ‘Destinations’), and transmits messages to those tools. 

Archived copies can also be sent to your storages systems (e.g. DBs, data warehouses, etc.).When you implement Segment, you add the Segment code to your website, app, or server, which generates messages based on specific triggers you define (e.g. a snippet that you copy and paste into the HTML of a website to track page views).The most basic Segment message requires only a userID or anonymousID; all other fields are optional to allow for maximum flexibility. 

However, a normal Segment message has three main parts: the [common fields](https://segment.com/docs/connections/spec/common/), the [“context” object](https://segment.com/docs/connections/spec/common#context), and the properties (if it’s an event) or traits (if it’s an object).Other parts of the Segment platform are: Privacy Portal, Protocols, and Engage. 

Connect to Segment using your SSG username and password at: https://app.segment.com/login? 


What is Snowflake?
Snowflake enables customers to consolidate data into a single source to drive business insights, build data-driven applications and share data.

Its platform unifies data and supports a variety of workloads, including data warehousing, data lakes, data engineering, data science, data application development, and data sharing.

It also provides an integrated, end-to-end solution that delivers insights, data transformations, and data sharing.


Connecting to the Snowflake Platform
Prerequisites 

Download and install SnowSQL 1.2.17 or higher at: [SnowSQL - Snowflake Developers](https://developers.snowflake.com/snowsql/)    


Log in to Snowflake using the following credentials:

URL: https://spotlightsportsgroup.eu-west-1.snowflakecomputing.com/

Username & Password: ask a member of the Janus Native Apps Automation team

Email: [frederick.amponsah@spotlightsportgroup.com](mailto:frederick.amponsah@spotlightsportgroup.com)


Open a Worksheet in Snowflake and run the following command: 


desc user QA_APIUser;
 




If you receive the following error: Observed error: [Errno 13] Permission denied: ‘/Users/snowsql_rt.log_bootstrap’ then open the ~/.snowsql/config file with a text editor and change this line:


log_file = ../snowsql_rt.log
to


log_file = ~/.snowsql/snowsql_rt.log
 


To verify the SnowSQL installation was successful, open a SnowSQL terminal window and run: 


snowsql -v
If you get an SnowSQL Command not found error, follow the steps in the following link to resolve it: [Snowflake: Command Not Found: SnowSQL](https://bigdatadave.com/2020/07/28/snowflake-command-not-found-snowsql/) 

If the issue is successfully resolved then you should see the SnowSQL version number listed


4. The Snowflake API: [Getting Started With Snowflake SQL API](https://quickstarts.snowflake.com/guide/getting_started_snowflake_sql_api/index.html?index=..%2F..index#1) 

 

[kb-how-to-article](https://racingpost.atlassian.net/wiki/label/QA/kb-how-to-article)
[automation](https://racingpost.atlassian.net/wiki/label/QA/automation)
[analytics](https://racingpost.atlassian.net/wiki/label/QA/analytics)