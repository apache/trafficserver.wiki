# ATS Summit December 2026

> **Upcoming.** Wednesday, December 2 and Thursday, December 3, 2026, 8:00 AM to 12:00 PM Pacific.
> Join on Google Meet at https://meet.google.com/mbf-gtye-ref, or dial (US) +1 515-518-1933,
> PIN 564 080 053# ([more phone numbers](https://tel.meet/mbf-gtye-ref?pin=2193701063658)).
> Announced on [dev@](https://lists.apache.org/thread/hxrzs2542qyrkvplzlxhf87g2rsbbbvd).

## Overview

The Apache Traffic Server community is holding a virtual summit in December 2026, open to
contributors, users, and anyone interested in ATS. Most of the time goes to deciding what goes
into ATS 11.

## Details

| | |
|---|---|
| **Dates** | Wednesday, December 2 & Thursday, December 3, 2026 |
| **Time** | 8:00 AM – 12:00 PM Pacific (two half-days) |
| **Format** | Virtual, Google Meet |

## Call for talks

To present, send one to two sentences about the topic and the amount of time you need (e.g. 30
or 60 minutes) to summits@trafficserver.apache.org by **Friday, November 13**. Talks are informal
and a starting point for design discussions. Talks about ATS 11 work run inside the ATS 11 blocks.

## Topics

- What goes into ATS 11: scope, breaking changes, the YAML configuration work, and a target date
- ATS performance scaling
- HTTP/2 to origin and HTTP/3 performance
- Integrating Suricata into a Distributed Firewall
- CI on GitHub Actions
- Security releases and release cadence
- abuse_shield and Udi Table
- Quick QUIC: the QUIC paths in ATS today
- New HRW4u features
- Uranium: a pytest framework
- State of ATS
- Doxygen

## Agenda

The two ATS 11 open discussions have no slides, just a short framing to start each one.

### Day 1: Wednesday, December 2

| Time (Pacific) | Duration | Topic | Presenter | Slides |
|---|---|---|---|---|
| 8:00 – 8:30 | 30 min | **State of ATS**<br><sub>Release status and community health since the last summit.</sub> | Bryan | [PDF](https://raw.githubusercontent.com/wiki/apache/trafficserver/slides/2026-12/2026_12_State_of_ATS.pdf) |
| 8:30 – 9:00 | 30 min | **Uranium: a pytest framework**<br><sub>An overview of automated end to end testing with urtest.</sub> | Brian | [PDF](https://github.com/user-attachments/files/35766020/2026_12_Uranium.pdf) |
| 9:00 – 9:30 | 30 min | **Doxygen**<br><sub>Doxygen for the ATS source code.</sub> | Josiah | |
| 9:30 – 9:45 | 15 min | **Break** |  | |
| 9:45 – 10:30 | 45 min | **CI on GitHub Actions**<br><sub>What moving CI to GitHub Actions takes, what it costs, and what changes for PR authors. Leave with an owner and a cutover date.</sub> | Evan, Brian | |
| 10:30 – 10:45 | 15 min | **Quick QUIC**<br><sub>A short tour of the QUIC paths in ATS today, with questions.</sub> | Masakazu | |
| 10:45 – 11:15 | 30 min | **HTTP/2 to origin and HTTP/3 performance**<br><sub>Where each one stands and what each needs to make ATS 11.</sub> | Bryan | [PDF](https://raw.githubusercontent.com/wiki/apache/trafficserver/slides/2026-12/2026_12_HTTP2_to_origin_and_HTTP3_performance.pdf) |
| 11:15 – 12:00 | 45 min | **What goes into ATS 11: the current list (open discussion)**<br><sub>No slides. The current list goes on screen and the room argues it out: breaking changes, YAML configuration, the OpenSSL floor, new candidates. Ends with a draft cut line to sleep on.</sub> | Chris (moderator) | |

### Day 2: Thursday, December 3

| Time (Pacific) | Duration | Topic | Presenter | Slides |
|---|---|---|---|---|
| 8:00 – 8:10 | 10 min | **Day 2 kickoff and recap**<br><sub>The draft ATS 11 cut line and the CI decision.</sub> | Chris | |
| 8:10 – 8:40 | 30 min | **ATS 11: the cut line, the release timeline, an owner for each item (open discussion)**<br><sub>Lock the list. Set the branch cut, the first RC and the 11.0.0 target. Every item that made the cut leaves with a name on it.</sub> | Chris (moderator) | |
| 8:40 – 9:10 | 30 min | **abuse_shield and Udi Table**<br><sub>Automated blocking of abusive clients.</sub> | Brian | [PDF](https://github.com/user-attachments/files/35995292/abuse_shield.pdf) |
| 9:10 – 9:55 | 45 min | **Integrating Suricata into a Distributed Firewall**<br><sub>Based on Susan's SuriCon 2026 talk. Suricata, the open-source intrusion detection and prevention engine, runs inside a distributed firewall, and ATS figures prominently in that architecture.</sub> | Susan | [PDF](https://github.com/user-attachments/files/35834537/Aviatrix.DCF.ATS.2026.talk.pdf) |
| 9:55 – 10:10 | 15 min | **Break** |  | |
| 10:10 – 10:20 | 10 min | **New HRW4u features**<br><sub>A short talk on what is new in HRW4u.</sub> | Juan | |
| 10:20 – 11:00 | 40 min | **ATS performance scaling**<br><sub>How ATS scales, with time for questions.</sub> | Chris | |
| 11:00 – 11:45 | 45 min | **Security releases and release cadence**<br><sub>Kyle presents how often security releases ship and how they are scheduled, which release lines get them, and whether 11.0.0 ships with one, then takes questions. 2:00 PM Eastern.</sub> | Kyle | [PDF](https://raw.githubusercontent.com/wiki/apache/trafficserver/slides/2026-12/2026_12_The_Window_Is_Closing.pdf) |
| 11:45 – 12:00 | 15 min | **Wrap-up: decisions, owners, next summit**<br><sub>Read back every decision and owner into the notes doc.</sub> | Chris | |
