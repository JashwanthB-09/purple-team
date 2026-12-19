# Troubleshooting Ubuntu log forwarding to Splunk

I couldn't find my Ubuntu system logs in Splunk. At first I suspected a connection problem between the VM and my Windows host. Then I found **767 events from Ubuntu in 15 minutes**. All of them came from two files belonging to the forwarder.

| Field | What I recorded |
| --- | --- |
| Status | Verified forwarding for `/var/log/auth.log` on 19 December. `/var/log/syslog` remains open. |
| Objective | Confirm that I can find a new Ubuntu system event in Splunk before running my first network exercise. |
| Lab setup | Ubuntu VM with Splunk Universal Forwarder, VMware NAT and Splunk Enterprise on Windows |
| Initial time window | 17 December 2026, 16:25:38 to 16:40:38 IST (UTC+05:30) |
| Log sources | Splunk's `_internal` index, the forwarder's `metrics.log` and `splunkd.log`, Ubuntu authentication events from `/var/log/auth.log` and a planned check of `/var/log/syslog` |

## Initial checks on 17 December

1. I confirmed that Splunk was listening on TCP port `9997` on Windows. The inbound firewall rule allowed that port.
2. On Ubuntu, I checked the running `splunkd` processes and ran `sudo /opt/splunkforwarder/bin/splunk btool outputs list` to see the configured destinations.
3. I found two receiver addresses. Both belonged to VMware adapters on the same Windows host. The connection test from Ubuntu succeeded, and Splunk's receiver metrics showed traffic through both addresses.
4. I checked the licence page after a search failed. The Enterprise trial had expired on 22 November 2026. I could still search `_internal`, so I used it to check what Splunk had received.

## How I checked the connection

I used the receiver's connection records to check which addresses were sending data. I replaced my VM's hostname with `ubuntu-lab` in the two connection searches below.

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

## Findings on 17 December

The `host` field told me which machine sent the events. The `source` field showed me why I still couldn't confirm that Splunk was collecting Ubuntu system logs.

- **Search access.** The expired trial blocked my search across normal data indexes. The internal search still worked.
- **Ubuntu system logs.** I confirmed that `/var/log/syslog` existed. A separate 24-hour check of `per_source_thruput` showed no entries for that file. I still need to check whether the forwarder monitors it and whether its service account can read it.

I prepared a script to check file access, add a syslog input if needed and write a test message. I tested it in a simulation and staged it through VMware Tools. At that stage I left the live forwarder configuration, firewall and licence unchanged.

## Ubuntu authentication logs

On 19 December 2026, my first 24-hour search returned **zero events**. The forwarder had an established TCP connection to port `9997`, so I checked which files it collected and whether it could read them.

![Splunk returned zero events for the 24-hour search before I added the input](./images/auth-log/before.png)

### Check the input and file access

`etc/system/local/inputs.conf` was missing. I used `btool` to see the combined configuration across all input files. The listed monitors covered the forwarder's own files. None covered `/var/log/auth.log`.

```bash
sudo -u splunkfwd /opt/splunkforwarder/bin/splunk btool inputs list | grep '^\[monitor://'
ls -l /var/log/auth.log
sudo -u splunkfwd test -r /var/log/auth.log && echo "Readable" || echo "Not readable"
```

The file belonged to `syslog:adm` with mode `0640`. The service account `splunkfwd` was outside that group and the check returned `Not readable`.

### Grant read access and add the monitor

I gave the service account read access to this file only. The first permission check still reported a failure, so I inspected the access control list and tried reading a line as the service account.

```bash
sudo setfacl -m u:splunkfwd:r /var/log/auth.log
sudo getfacl /var/log/auth.log
sudo -u splunkfwd head -n 1 /var/log/auth.log
```

I saw `user:splunkfwd:r--` and the first log line printed successfully. I then added the missing input.

```bash
sudo -u splunkfwd /opt/splunkforwarder/bin/splunk add monitor /var/log/auth.log
sudo -u splunkfwd /opt/splunkforwarder/bin/splunk list monitor
```

The CLI confirmed `Added monitor of '/var/log/auth.log'.` If the CLI requests a login, use the credentials configured on the Universal Forwarder. After log rotation, check that the service account can still read the replacement file.

### Verify a fresh event in Splunk

I wrote a test message and found it in the local log. The example below uses a fresh marker for each run. In the screenshots, the original test marker is `JASH_SPLUNK_TEST_123`.

```bash
marker="AuthLab-$(date +%s)"
echo "$marker"
logger -p authpriv.notice "$marker"
sleep 2
sudo -u splunkfwd tail -n 15 /var/log/auth.log
```

The Ubuntu log shows the marker at 18:43:18 IST.

![Ubuntu auth.log showing the test message written by logger](./images/auth-log/ubuntu.png)

In Search & Reporting, I selected **Last 24 hours** and grouped events by machine and file.

```spl
index=*
| stats count by host source
```

The same search now returned 85 events from one file.

![Splunk groups 85 events under the Ubuntu host and /var/log/auth.log](./images/auth-log/count.png)

I then opened the events for the authentication log and compared the message and timestamp with the Ubuntu terminal.

```spl
index=* source="/var/log/auth.log"
```

The row at **18:43:18.967** contains `JASH_SPLUNK_TEST_123`.

![Splunk Events view showing the same test marker and timestamp as Ubuntu](./images/auth-log/received.png)

| Evidence | Result |
| --- | --- |
| Host and source | `victim-VMware-Virtual-Platform` · `/var/log/auth.log` |
| Events in the 24-hour search | 85 |
| Test message | Same marker on Ubuntu and in Splunk at 18:43:18 IST on 19 December 2026 |

The matching message confirmed that a new event reached Splunk. The **85 events** include routine session and command records. I still need to generate a controlled failed `sudo` attempt and verify its own event before reporting a detection.

## Follow-up for Ubuntu syslog

- [ ] Confirm the current licence status. The 19 December search across normal indexes succeeded.
- [ ] Check that the forwarder can read `/var/log/syslog`. If the file has no active input, add one for the `main` index.
- [ ] Generate a unique message on Ubuntu and confirm it reaches the local file.
- [ ] Find the same marker in Splunk and compare the host, source and event time.

### How I'll test Ubuntu syslog

I'll use `logger` to write a test message with the current Unix timestamp in its name. That gives me a marker I can recognise even if I've run the test before. I'll use `grep` to check that Ubuntu recorded it locally first.

```bash
marker="UbuntuSplunkTest-$(date +%s)"
logger -t splunk-lab "$marker"
sleep 2
sudo grep -F "$marker" /var/log/syslog
```

This is the path I expect the message to take through my lab.

```text
Ubuntu VM  →  /var/log/syslog  →  Universal Forwarder  →  TCP 9997  →  Splunk on Windows
```

### How I read the Splunk query

Once I see the marker in the local file, I'll run this Search Processing Language (SPL) query in Splunk.

```spl
index=main host="ubuntu-lab" source="/var/log/syslog" UbuntuSplunkTest* earliest=-15m
| table _time host source _raw
```

The first line filters the events. I want all five conditions to match.

| Search term | What I'm checking |
| --- | --- |
| `index=main` | I search the index I plan to use for the Ubuntu syslog input. |
| `host="ubuntu-lab"` | I limit the search to my Ubuntu VM. I replace `ubuntu-lab` with the actual host value when I run it. |
| `source="/var/log/syslog"` | I select the system log file. This filter excludes the forwarder's own `metrics.log` and `splunkd.log` events. |
| `UbuntuSplunkTest*` | The `*` wildcard matches any suffix after `UbuntuSplunkTest`, including the timestamp I added. |
| `earliest=-15m` | I look back 15 minutes so I can find the event I just generated. |

The pipe (`|`) passes the matching events to `table`. I chose four columns so I can compare the event time (`_time`), machine (`host`), file (`source`) and original log message (`_raw`) with what I saw on Ubuntu.

### What would count as a match?

This is an example of the result I expect. I haven't verified a live syslog event yet.

| `_time` | `host` | `source` | `_raw` |
| --- | --- | --- | --- |
| 16:30:00 IST | `ubuntu-lab` | `/var/log/syslog` | `Dec 17 16:30:00 ubuntu-lab splunk-lab: UbuntuSplunkTest-1797505200` |

The wildcard could also find an earlier test. I'll mark this check complete only when the exact marker I found with `grep` appears in `_raw` for the expected host and source.

### Why this matters for purple teaming

In my first exercise, I'll generate controlled activity on the red team side and look for the expected evidence on the blue team side. If a search comes back empty, I need to know whether Ubuntu recorded the event, whether Splunk received it and whether my query matched it. Checking each step helps me narrow down where the evidence went missing.
