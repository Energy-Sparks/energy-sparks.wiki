We use [GoodJob](https://github.com/bensheldon/good_job) for running out background processes.

In addition to the web application, there are a number of background processes that automatically run at different times of the day. These are triggered via cron. The [latest configuration can be found here](https://github.com/Energy-Sparks/energy-sparks/blob/master/.ebextensions/cronjob.config).

Some application reports and tasks also trigger background jobs.

Data delivered via email is processed [as the emails are received](https://github.com/Energy-Sparks/energy-sparks/wiki/How-does-it-fit-together%3F#email)

