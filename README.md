# Purple Team Lab

I set up this VMware lab to practise connecting network activity with the logs a SOC analyst would investigate. I verified that a test message written to `/var/log/auth.log` on Ubuntu reached Splunk on Windows. My next step is to check how a failed `sudo` attempt appears in those logs.

[**Ubuntu authentication logs in Splunk**](./troubleshoots/ubuntu-auth-log-forwarding.md) — A step-by-step walkthrough with seven screenshots showing how I traced an empty search to a permissions problem and a missing file monitor.

## Lab setup

| Component | Role |
| --- | --- |
| VMware | Runs the Kali Linux and Ubuntu virtual machines |
| Kali Linux | Generates controlled activity for planned lab exercises |
| Ubuntu | Provides system and event logs for investigation |
| Splunk | Runs on Windows and receives logs from the Ubuntu forwarder |

## Investigation workflow

1. Pick one observable network event and define the evidence expected in the logs.
2. Record a short baseline of normal activity.
3. Run the exercise in VMware, note its time window, and collect the relevant logs.
4. Search the logs in Splunk. Compare the result with the baseline and record the evidence and any false positives.
5. Save the query and an example using synthetic or redacted values in the [investigation template](./investigations/template.md).

## Progress

- [x] Set up VMware with Kali Linux and Ubuntu.
- [x] [Verify the Ubuntu forwarder connection to Splunk](./troubleshoots/ubuntu-splunk-forwarding.md).
- [x] [Fix authentication log permissions and verify a fresh event in Splunk](./troubleshoots/ubuntu-auth-log-forwarding.md).
- [ ] Verify a failed `sudo` attempt in Splunk.
- [ ] Confirm that a test event from `/var/log/syslog` appears in Splunk.
- [ ] Run the first network exercise and collect the resulting logs.
- [ ] Document and validate the first Splunk investigation.
