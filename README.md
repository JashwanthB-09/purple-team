# Purple Team Lab

I set up this VMware lab to practise connecting network activity with the logs a SOC analyst would investigate. I've verified that Splunk receives the Ubuntu forwarder's own logs. My next step is to confirm that Ubuntu system logs arrive before I run the first network exercise.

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
- [x] [Verify the Ubuntu forwarder connection to Splunk](./investigations/ubuntu-splunk-forwarding.md).
- [ ] Confirm that a test event from `/var/log/syslog` appears in Splunk.
- [ ] Run the first network exercise and collect the resulting logs.
- [ ] Document and validate the first Splunk investigation.
