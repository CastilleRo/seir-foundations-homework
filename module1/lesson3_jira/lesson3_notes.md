# Lesson 3 notes: Jira + Slack integration (BAM extra credit)

This work was done on Mon Nov 23, 2026, after the Nov 17 deadline. I did BAM_5.2 to BAM_5.6. BAM_5.1 and BAM_5.7 were not done.

## BAM section

All terminal screenshots below were taken on the same EC2 instance, launched from my saved bank AMI, and later imaged and terminated.

| Item | What it proves | Screenshot | Instance ID |
|------|----------------|------------|-------------|
| BAM_5.2 | `python3 jira.py --verify` succeeds | `screenshots/BAM_5.2.jpg` | `i-01d9bfcf0e7ec6ae6` |
| BAM_5.3 | `python3 incident.py --test` returns a Jira key and Slack outcome (BAI-7, `slack_status: sent`) | `screenshots/BAM_5.3.jpg` | `i-01d9bfcf0e7ec6ae6` |
| BAM_5.4 | The Slack alert contains a clickable Jira link | `screenshots/BAM_5.4.jpg` | (browser, clock visible) |
| BAM_5.5 | The Jira issue BAI-7 exists in the BAI project | `screenshots/BAM_5.5.jpg` | (browser, clock visible) |
| BAM_5.6 | Same incident ID twice returns the same Jira key (BAI-8) | `screenshots/BAM_5.6.jpg` | `i-01d9bfcf0e7ec6ae6` |

Note: my laptop clock is on a different time zone from the EC2 instance and Slack, so the browser screenshots show a later local time than the Slack message times.

### How the flow works (BAM_5.5)

An agent calls `incident.py` with a problem report, and `incident.py` is the component that coordinates everything. It first creates a Jira issue in my BAI project by calling the Jira REST API through `jira.py`, using the site URL, email and API token from my `.env` file. Only after Jira returns an issue key does `incident.py` call `slack.py` to send the alert. Jira is called before Slack so that the Slack message can include the link to the real ticket. Slack then posts the alert through the webhook, with the incident ID and the Jira URL in the message. I verified both results: the command printed `jira_created: true` and `slack_status: sent`, I saw BAI-7 in the Jira list, and I saw the alert in Slack with the working link.

### Troubleshooting note

My first `jira.py --verify` returned an HTTP 404, and a direct API check returned HTTP 401, so Jira was rejecting my login. I checked the length of the values in `.env` without printing them. My API token was 384 characters instead of the expected 192, because I had pasted it twice. I re-entered it once with a hidden prompt, and `--verify` then connected to the BAI project. I found the same mistake in my Slack webhook (243 characters instead of 81, pasted three times), and fixing it made `slack.py --test` succeed. After I rotated the webhook, the alerts arrived through the Balerica AI app in Slack.

### Duplicate check (BAM_5.6)

`incident.py` stores each incident ID in a local state database, set by `INCIDENT_STATE_DB=data/incident_state.db` in `.env`. When I ran `bam_dup_check.py` twice with the ID `BAM-DUP-SHIBUMI-001`, the first run created BAI-8 and sent the Slack alert (`jira_created: True`). The second run found the ID already recorded and returned the same key, BAI-8, with `jira_created: False` and `slack_status: already_sent`, so no second ticket or alert was created. A different incident ID would not match anything in the database, so it would be treated as a new incident and create a new Jira ticket and a new Slack alert.
