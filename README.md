# Purple Team Lab

I set up this VMware lab to practise connecting network activity with the logs a SOC analyst would investigate. The VMware setup is complete. The first network simulation and Splunk investigation are planned.

## Lab setup

| Component | Role |
| --- | --- |
| VMware | Runs the Kali Linux and Ubuntu virtual machines |
| Kali Linux | Generates controlled activity for planned lab exercises |
| Ubuntu | Provides system and event logs for investigation |
| Splunk | Planned workspace for querying and reviewing lab events |

## Investigation workflow

1. Pick one observable network event and define the evidence expected in the logs.
2. Record a short baseline of normal activity.
3. Run the exercise in VMware, note its time window, and collect the relevant logs.
4. Search the logs in Splunk. Compare the result with the baseline and record the evidence and any false positives.
5. Save the query and an example using synthetic or redacted values in the [investigation template](./investigations/template.md).

## Progress

- [x] Set up VMware with Kali Linux and Ubuntu.
- [ ] Run the first network exercise and collect the resulting logs.
- [ ] Document and validate the first Splunk investigation.
