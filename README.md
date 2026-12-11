# Wazuh IOC Rules (Lab)

Two small detection rules and a custom decoder I wrote for my Wazuh lab.

Think of a bouncer with a list of banned names. If a log line mentions a name on the list, Wazuh raises a level 10 alert. Without a match, an ordinary event stays at its normal, lower level.

> Lab use only. Every domain and IP here is a reserved example (`.test` domains and `203.0.113.x`), not real threat intelligence.

## What's in here

- `rules/lab-ioc-rules.xml`: the rules
  - **100110:** an SSH event whose source IP is on my bad-IP list (level 10)
  - **100120:** a proxy log line whose destination host is on my fake domain list. It also catches subdomains (level 10)
  - **100100:** my first attempt, a plain text match. Retired and kept as a comment, because it matched too loosely
- `decoders/proxy-lab-decoder.xml`: splits a made-up `proxy-lab` log line into fields (action, host, URL, source IP)
- `lists/lab-bad-ips`: the example bad-IP list
- `config/ossec-snippet.xml`: the one line that loads the list

## How I tested it

I used `wazuh-logtest` (Wazuh v4.14.8) with three lines.

1. A proxy line to a listed domain:
   `Dec 10 01:02:03 proxy proxy-lab: GET http://evil-example.test/login from 198.51.100.7`
   The decoder pulled out `dsthost: evil-example.test`, and rule **100120** fired at **level 10**.
2. An SSH failure from an IP that is *not* on the list (the control):
   `Dec 10 01:02:02 host sshd[1234]: Failed none for root from 198.51.100.7 port 1066 ssh2`
   Only the ordinary rule **5716** fired, at **level 5**.
3. The same SSH failure from a listed IP:
   `Dec 10 01:02:02 host sshd[1234]: Failed none for root from 203.0.113.5 port 1066 ssh2`
   Rule **100110** fired at **level 10**.

The same event gets level 5 or level 10 depending on whether the IP is on the list. That difference is the point.

## How to use it

1. Copy the rules to `/var/ossec/etc/rules/` and the decoder to `/var/ossec/etc/decoders/`.
2. Copy the list to `/var/ossec/etc/lists/lab-bad-ips`.
3. Add the line from `config/ossec-snippet.xml` to the `<ruleset>` section of `ossec.conf`.
4. Restart the manager: `sudo systemctl restart wazuh-manager`.
5. Test with `sudo /var/ossec/bin/wazuh-logtest`.

## Limits

- Tested with `wazuh-logtest` and hand-written log lines only. I did not test on live traffic.
- The lists are tiny, hand-made and static. They aren't real threat intel and don't update.
- The `proxy-lab` log format is one I made up. A real proxy's format would need its own decoder.
- Rule 100120 matches the host only. It would miss an IOC that appears in a URL path, or a destination given as a raw IP.
- Rule 100110 only works for events decoded as SSH.
- I did not tune for false positives, and the rules aren't mapped to MITRE ATT&CK yet.
