# Troubleshooting Ubuntu log forwarding to Splunk

I couldn't find my Ubuntu system logs in Splunk. At first I suspected a connection problem between the VM and my Windows host. Then I found **767 events from Ubuntu in 15 minutes**. All of them came from two files belonging to the forwarder.

| Field | What I recorded |
| --- | --- |
| Status | In progress. I verified the forwarder connection. I still need to verify Ubuntu syslog. |
| Objective | Confirm that I can find a new Ubuntu system event in Splunk before running my first network exercise. |
| Lab setup | Ubuntu VM with Splunk Universal Forwarder, VMware NAT and Splunk Enterprise on Windows |
| Time window | 17 December 2026, 16:25:38 to 16:40:38 IST (UTC+05:30) |
| Log sources | Splunk's `_internal` index, the forwarder's `metrics.log` and `splunkd.log`, and the expected Ubuntu source `/var/log/syslog` |

## What I checked

1. I confirmed that Splunk was listening on TCP port `9997` on Windows. The inbound firewall rule allowed that port.
2. On Ubuntu, I checked the running `splunkd` processes and ran `sudo /opt/splunkforwarder/bin/splunk btool outputs list` to see the configured destinations.
3. I found two receiver addresses. Both belonged to VMware adapters on the same Windows host. The connection test from Ubuntu succeeded, and Splunk's receiver metrics showed traffic through both addresses.
4. I checked the licence page after a search failed. The Enterprise trial had expired on 22 November 2026. I could still search `_internal`, so I used it to check what Splunk had received.

## How I checked the connection

I used the receiver's connection records to check which addresses were sending data. I replaced my VM's hostname with `ubuntu-lab` in the searches below.

```spl
index=_internal source=*metrics.log* group=tcpin_connections hostname="ubuntu-lab" earliest=-1h
| stats count max(_time) as last_seen sum(kb) as KB by sourceIp hostname
| convert ctime(last_seen)
```

I then grouped the events from Ubuntu by source file.

```spl
index=_internal host="ubuntu-lab" earliest=-15m
| stats count as events latest(_time) as latest by host source
| convert ctime(latest)
```

## Baseline and evidence

I used this 15-minute window as a baseline for the forwarder's own activity. I ran no network simulation during this check.

| Source on Ubuntu | Events | Last event (IST) |
| --- | ---: | ---: |
| `/opt/splunkforwarder/var/log/splunk/metrics.log` | 662 | 16:40:16 |
| `/opt/splunkforwarder/var/log/splunk/splunkd.log` | 105 | 16:40:18 |
| **Total** | **767** | |

## Finding and validation

The `host` field told me which machine sent the events. The `source` field showed me why I still couldn't confirm that Splunk was collecting Ubuntu system logs.

- **Search access.** The expired trial blocked my search across normal data indexes. The internal search still worked.
- **Ubuntu system logs.** I confirmed that `/var/log/syslog` existed. A separate 24-hour check of `per_source_thruput` showed no entries for that file. I still need to check whether the forwarder monitors it and whether its service account can read it.

I prepared a script to check file access, add a syslog input if needed and write a test message. I tested it in a simulation and staged it through VMware Tools. I left the live forwarder configuration, firewall and licence unchanged.

## Follow-up

- [ ] Restore normal searches with a valid Splunk licence.
- [ ] Check that the forwarder can read `/var/log/syslog`. If the file has no active input, add one for the `main` index.
- [ ] Generate a unique message on Ubuntu and confirm it reaches the local file.

```bash
marker="UbuntuSplunkTest-$(date +%s)"
logger -t splunk-lab "$marker"
sleep 2
sudo grep -F "$marker" /var/log/syslog
```

- [ ] Search Splunk for the same marker, replacing the example hostname with my VM's hostname.

```spl
index=main host="ubuntu-lab" source="/var/log/syslog" UbuntuSplunkTest* earliest=-15m
| table _time host source _raw
```

I'll mark this check complete when the exact marker from `/var/log/syslog` appears in `_raw` for the Ubuntu host.
