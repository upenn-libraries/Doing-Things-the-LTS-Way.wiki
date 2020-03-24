# Adding Quay.io build notifications in Slack

These are quite skeletal. Feel free to expand with more detail.

## Get an incoming web hook for your Chanel

#### Prerequisites


- If you don't have a channel, create one; e.g., "#my-app-notifications"

#### Get the web hook URL

- Go to your workspace's web hook page: `https://<WORKSPACE>.slack.com/apps/A0F7XDUAZ-incoming-webhooks?next_id=0` 

> Is this the right way to do this? I can't for the life of me figure out how to navigate to this page from within a Slack workspace.

- Create the webhook URL: < https://slack.com/services/new/incoming-webhook> and copy it to the clipboard

#### Create Quay notifications

- Log into Quay.io

- Select the Repository

- On the repository page, click on the gear icon to configure the repo

- Scroll down to 'Events and Notifications'

- Click on 'Create notification'

- Select an event, like 'Docker Build Started'

- Leave 'With matching ref(s) (optional):' blank

- Under 'Then issue a notification', select 'Slack room notification'

- Paste the Slack webhook URL for your channel in the 'WWebhook URL:' field

- Optionally, give the notification a title.

- Click "Create Notification"

- Repeat for each event you want to be notified about