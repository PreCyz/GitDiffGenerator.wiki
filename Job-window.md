### Jobs

Application allows you to define and schedule jobs for item generations. Very important rule here is that:
***
**The job will be executed as long as the application is working!**
***

If you define a job and terminate the application and the execution time is riched, then the job will be executed next time you open the application once you confirm that. 

Job window looks as follows:

![Job window](https://github.com/PreCyz/GitDiffGenerator/blob/master/docs/wiki/job-window.png)

You are allowed to defined only 1 job. There are for types of jobs:
1. weekly,
2. every 2 weeks,
3. monthly,
4. your custom cron expression.

When you define the job and press `Schedule` button, then job will be saved and the clock will be started. If you want to change or delete the job, then you can do it here also. To change the job simply set new details and press `Schedule` button. If you want to cancel the job the just press `Cancel job` button.