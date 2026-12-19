# Why Ubuntu authentication logs were missing from Splunk

On 19 December 2026, Splunk showed **zero events** when I searched for Ubuntu logs. The Ubuntu VM already had an open connection to Splunk Enterprise on Windows. I found two problems on the VM. The forwarder could not read `/var/log/auth.log`, and its list of monitored files did not include that file.

After I fixed both, the same search returned **85 events**. To check whether Splunk was receiving new data, I followed one message from the Ubuntu terminal to the Splunk Events tab.

| Lab detail | Value |
| --- | --- |
| Ubuntu VM | `victim-VMware-Virtual-Platform` on VMware |
| Service account | `splunkfwd` runs the Universal Forwarder |
| File | `/var/log/auth.log` records authentication and other security activity on this VM |
| Receiver | Splunk Enterprise on Windows, TCP port `9997` |
| Test window | 19 December 2026, approximately 18:35–18:46 IST (UTC+05:30) |

## 1. Why did the search return zero events?

In **Search & Reporting**, I selected **Last 24 hours** and ran this search.

```spl
index=*
| stats count by host source
```

The first line searches the regular indexes I can access. The second line groups the results by machine (`host`) and file (`source`). I expected one row for my Ubuntu VM with `/var/log/auth.log` in the source column.

![Splunk shows zero events and an empty Statistics tab for the host and source search](https://raw.githubusercontent.com/JashwanthB-09/purple-team/63c751df05ccfeacabd983b2c4d4576d75ba0688/troubleshoots/images/auth-log/before.png)

**Figure 1.** The search finished at 18:35 with **0 events**. The empty Statistics tab gave me no file to inspect. In my [earlier connection check](./ubuntu-splunk-forwarding.md#baseline-and-evidence), I had found 767 records in Splunk’s internal index. They came from the forwarder’s own logs. That explained how the connection could be working while this search was empty.

## 2. Was the forwarder watching the right file?

On Ubuntu, I checked the connection and the list of configured file monitors.

```bash
sudo ss -tnp | grep 9997
sudo -u splunkfwd /opt/splunkforwarder/bin/splunk btool inputs list | grep '^\[monitor://'
```

The first command showed an established connection (`ESTAB`) from `splunkd` to port `9997`. The second command answered a different question. Which files had I asked the forwarder to collect?

I used `btool` because the local `etc/system/local/inputs.conf` file was missing. Splunk can load settings from several locations, and `btool` combines them. The listed paths covered the forwarder’s own files. I found no monitor for `/var/log/auth.log` or its parent directory.

Before adding a monitor, I checked whether the service account could open the file.

## 3. Could the service account read the log?

```bash
ls -l /var/log/auth.log
sudo -u splunkfwd test -r /var/log/auth.log && echo "Readable" || echo "Not readable"
```

![Ubuntu lists auth.log with owner syslog and group adm, then prints Not readable for splunkfwd](https://raw.githubusercontent.com/JashwanthB-09/purple-team/63c751df05ccfeacabd983b2c4d4576d75ba0688/troubleshoots/images/auth-log/unreadable.png)

**Figure 2.** The first line showed that the file existed. The permissions `-rw-r-----` gave the owner (`syslog`) read and write access and the group (`adm`) read access. Other users had no access. The last line showed **Not readable**.

Running the test as `splunkfwd` mattered. An administrator could open the file even if the process responsible for forwarding it could not.

## 4. How I fixed and verified read access

I used a file access control list (ACL) to give `splunkfwd` read access to this one file. I left the file owner and group in place.

```bash
sudo setfacl -m u:splunkfwd:r /var/log/auth.log
```

The quick check still printed `Not readable` immediately after the change. I checked the permission entry, the account’s groups and the directories leading to the file. Then I tried reading the first line as the forwarder.

```bash
sudo getfacl /var/log/auth.log
id splunkfwd
namei -l /var/log/auth.log
sudo -u splunkfwd head -n 1 /var/log/auth.log
```

![Ubuntu shows the read ACL for splunkfwd and successfully prints the first line of auth.log](https://raw.githubusercontent.com/JashwanthB-09/purple-team/63c751df05ccfeacabd983b2c4d4576d75ba0688/troubleshoots/images/auth-log/read-access.png)

**Figure 3.** The entry `user:splunkfwd:r--` shows the new permission. At the bottom, `head` printed a timestamped record. The words “Failed to activate service” belong to an older log entry. Seeing that text confirmed that the file read succeeded. The screenshot does not explain why the earlier quick check still failed.

**After log rotation**, Ubuntu may create a replacement file. If events stop arriving, repeat the read check on the current file.

## 5. How I added the missing monitor

With read access confirmed, I told the Universal Forwarder to collect the file and then requested the list of monitors.

```bash
sudo -u splunkfwd /opt/splunkforwarder/bin/splunk add monitor /var/log/auth.log
sudo -u splunkfwd /opt/splunkforwarder/bin/splunk list monitor
```

![The command output confirms that Splunk added a monitor for /var/log/auth.log](https://raw.githubusercontent.com/JashwanthB-09/purple-team/63c751df05ccfeacabd983b2c4d4576d75ba0688/troubleshoots/images/auth-log/monitor.png)

**Figure 4.** The important line is near the top, just below the ownership warnings. It says `Added monitor of '/var/log/auth.log'.` The longer list below starts with Splunk’s own directories. The confirmation told me the forwarder accepted the input. I still needed evidence that a new event reached Windows.

If the CLI asks for a login, use the account configured on the Universal Forwarder. The Ubuntu account used for `sudo` and the Splunk Web account can have different credentials.

## 6. How I created a message I could trace

I used `logger` to send a distinctive message to Ubuntu’s logging service. On this VM, the `authpriv` facility routes the message to the authentication log. The `notice` part sets its priority. I then read the last 15 lines as the forwarder.

```bash
logger -p authpriv.notice "JASH_SPLUNK_TEST_123"
sudo -u splunkfwd tail -n 15 /var/log/auth.log
```

![Ubuntu displays the test message JASH_SPLUNK_TEST_123 in auth.log at 18:43:18 IST](https://raw.githubusercontent.com/JashwanthB-09/purple-team/63c751df05ccfeacabd983b2c4d4576d75ba0688/troubleshoots/images/auth-log/ubuntu.png)

**Figure 5.** I found `victim: JASH_SPLUNK_TEST_123` at **18:43:18.967346 IST**. This gave me a message and a timestamp to compare with Splunk. If the message had been missing here, I would have checked Ubuntu’s logging rules first.

For another run, use a new message so an old event cannot be mistaken for the new one.

```bash
marker="AuthLab-$(date +%s)"
echo "$marker"
logger -p authpriv.notice "$marker"
```

## 7. Which file supplied the 85 events?

I returned to Splunk and repeated the search from Figure 1 with the same **Last 24 hours** setting.

```spl
index=*
| stats count by host source
```

![One Statistics row shows 85 events for victim-VMware-Virtual-Platform from /var/log/auth.log](https://raw.githubusercontent.com/JashwanthB-09/purple-team/63c751df05ccfeacabd983b2c4d4576d75ba0688/troubleshoots/images/auth-log/count.png)

**Figure 6.** At 18:45 the Statistics tab contained one row. Reading across it answered three questions.

| Column | What I saw | What it established |
| --- | --- | --- |
| `host` | `victim-VMware-Virtual-Platform` | The events belonged to the expected Ubuntu VM. |
| `source` | `/var/log/auth.log` | Splunk had indexed records from the file I added. |
| `count` | 85 | The search matched 85 records in this window, including routine activity. |

The count alone could include older lines already in the file when I added the monitor. To verify fresh data, I looked for the message from Figure 5.

## 8. Did the exact message arrive?

I filtered the search to the authentication log and opened the **Events** tab so I could read the original lines.

```spl
index=* source="/var/log/auth.log"
```

![The Splunk Events tab shows JASH_SPLUNK_TEST_123 at 18:43:18.967 alongside routine sudo session activity](https://raw.githubusercontent.com/JashwanthB-09/purple-team/63c751df05ccfeacabd983b2c4d4576d75ba0688/troubleshoots/images/auth-log/received.png)

**Figure 7.** The event at **18:43:18.967** contains the same marker I saw in Ubuntu. Splunk displays milliseconds in the Time column. The raw event preserves the longer timestamp.

| What I compared | Ubuntu terminal | Splunk event |
| --- | --- | --- |
| Message | `JASH_SPLUNK_TEST_123` | `JASH_SPLUNK_TEST_123` |
| Local time | 18:43:18.967346 IST | 18:43:18.967 IST in the Time column |
| File | `/var/log/auth.log` | `source=/var/log/auth.log` |

To isolate that row in a busy log, select a time range covering the test and search for the exact marker. For a new run, substitute the value printed by `echo "$marker"`.

```spl
index=* host="victim-VMware-Virtual-Platform" source="/var/log/auth.log" "JASH_SPLUNK_TEST_123"
| table _time host source _raw
```

## Result and next check

I verified that a fresh message travelled from Ubuntu’s authentication log through the Universal Forwarder to Splunk Enterprise. The 85 records include routine commands and session activity. **The test verified log delivery.** A failed-password detection still needs its own controlled test.

My next check is to record the time of a failed `sudo` attempt on the lab VM and compare the local failure message with the corresponding Splunk event. The [separate syslog test](./ubuntu-splunk-forwarding.md#follow-up-for-ubuntu-syslog) remains open.
