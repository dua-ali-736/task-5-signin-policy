```python
import pandas as pd

people = pd.read_csv("people.csv")
travel = pd.read_csv("travel.csv")
sign_ins = pd.read_csv("sign_ins.csv")

sign_ins["date"] = pd.to_datetime(sign_ins["time"]).dt.strftime("%Y-%m-%d")
non_india = sign_ins[sign_ins["country"] != "India"].copy()

def has_trip(r):
    m = travel[
        (travel["account"] == r["account"]) &
        (travel["country"] == r["country"]) &
        (travel["from"] <= r["date"]) &
        (r["date"] <= travel["until"])
    ]
    return len(m) > 0

non_india["approved"] = non_india.apply(has_trip, axis=1)
unapproved_accts = sorted(non_india[~non_india["approved"]]["account"].unique())
print("Unapproved count:", len(unapproved_accts))
print(", ".join(f"`{a}`" for a in unapproved_accts))


```

```text
Unapproved count: 40
`GCL007`, `GCL015`, `GCL017`, `GCL033`, `GCL036`, `GCL037`, `GCL041`, `GCL048`, `GCL049`, `GCL054`, `GCL055`, `GCL067`, `GCL075`, `GCL078`, `GCL080`, `GCL086`, `GCL087`, `GCL097`, `GCL103`, `GCL109`, `GCL112`, `GCL125`, `GCL129`, `GCL130`, `GCL132`, `GCL135`, `GCL140`, `GCL162`, `GCL163`, `GCL164`, `GCL167`, `GCL168`, `GCL173`, `GCL174`, `GCL179`, `GCL180`, `GCL181`, `GCL183`, `GCL184`, `GCL190`



# Task 5: Multi-Factor Sign-In Policy and Rollout

## Step 1: Decision Chart

```text
Sign-in attempt arrives
  │
  ├──► emergency-admin? ──► ALLOW (+ raise alert every time)
  │
  ├──► Service account (svc-backup, svc-sms, svc-scanner)?
  │       ├──► Own IP + modern protocol? ──► ALLOW
  │       ├──► Own IP + old protocol + valid exception not past end date? ──► ALLOW
  │       └──► Anything else? ──► BLOCK
  │
  ├──► Old mail protocol?
  │       ├──► Valid exception not past end date? ──► ALLOW
  │       └──► Otherwise? ──► BLOCK
  │
  ├──► Country != India?
  │       ├──► Approved trip in travel.csv for account, date, and country? ──► ALLOW
  │       └──► Otherwise? ──► BLOCK
  │
  ├──► 10+ failed tries in last 10 minutes (not counting this one) AND unmanaged device?
  │       └──► BLOCK
  │
  ├──► High app (Finance System, Admin Portal, VPN)?
  │       ├──► password+app or passkey on managed device? ──► ALLOW
  │       ├──► password+app or passkey on other device? ──► ASK
  │       └──► Anything weaker? ──► BLOCK
  │
  └──► Normal app (all other apps)?
          ├──► passkey or password+app? ──► ALLOW
          ├──► password+sms on managed device? ──► ALLOW
          ├──► password+sms on other device? ──► ASK
          └──► password only? ──► ASK

```

## Step 2: Sign-In Counts (`sign_ins.csv` — 10,362 Total)

* **By method:**
* `password`: **5,546**
* `password+sms`: **3,198**
* `password+app`: **1,296**
* `passkey`: **322**


* **By app:**
* `Mail`: **4,141**
* `Roster`: **2,178**
* `Booking Console`: **1,623**
* `Bus Tracking`: **1,202**
* `VPN`: **825**
* `Finance System`: **221**
* `Admin Portal`: **172**


* **By country:**
* `India`: **9,696**
* `Other`: **651**
* `Nepal`: **8**
* `Singapore`: **7**



## Step 3: Strange Sign-Ins (Non-India Without Approved Trip in `travel.csv`)

Approved trips in `travel.csv` are only `GCL172` in `Nepal` (`2026-11-16` to `2026-11-20`) and `GCL166` in `Singapore` (`2026-11-23` to `2026-11-27`). All **651** sign-ins with `country == "Other"` did not match an approved trip, across these **40 accounts**:

`GCL007`, `GCL015`, `GCL017`, `GCL033`, `GCL036`, `GCL037`, `GCL041`, `GCL048`, `GCL049`, `GCL054`, `GCL055`, `GCL067`, `GCL075`, `GCL078`, `GCL080`, `GCL086`, `GCL087`, `GCL097`, `GCL103`, `GCL109`, `GCL112`, `GCL125`, `GCL129`, `GCL130`, `GCL132`, `GCL135`, `GCL140`, `GCL162`, `GCL163`, `GCL164`, `GCL167`, `GCL168`, `GCL173`, `GCL174`, `GCL179`, `GCL180`, `GCL181`, `GCL183`, `GCL184`, `GCL190`

## Step 4: Night of 24 November

In the early hours of **24 November 2026** (`01:30:00` to `03:53:51`), there were **651** non-India (`Other`) sign-in attempts across **40 accounts**. **Yes, one of them worked:** account **`GCL183`** had a **successful** sign-in on **`Mail`** using **`password`** only at **`2026-11-24 03:15:04`** from `country == "Other"` (`192.0.2.107`).

## Step 5: Second-Step Choices for Three Groups

Out of **204** real staff (`kind == "person"`), **34** have no smartphone (`has_smartphone == "no"`) and **39** use a shared computer (`uses_shared_computer == "yes"`):

* **Group 1 — Staff who share a computer and have a smartphone (27 people in Depots):** **Passkey on own phone** (QR code) or **Code app** (`0` INR/person), because it works on shared computers without saving permanent credentials on the shared machine.
* **Group 2 — Staff who have no smartphone and share a computer (12 people in Depots):** **Printed one-time codes** (`5` INR/person), because it requires no smartphone and works on shared computers.
* **Group 3 — Staff who have no smartphone and do not share a computer (22 people across departments):** **Printed one-time codes** (`5` INR/person) or **SMS code** (`18` INR/person), because it can be used without a smartphone.

## Step 6: Five-Sentence Rules & 20 Manual Decisions

### Five-Sentence Summary of the Rules

1. Emergency admin signs in with an alert, while service accounts only sign in from their own address and allowed protocol.
2. Old mail protocol is blocked unless an exception has not ended.
3. Sign-ins outside India are blocked unless listed on an approved trip for that account, date, and country.
4. Ten or more failed tries in 10 minutes on an unmanaged device are blocked.
5. High apps require `password+app` or `passkey` (allowed on managed devices, asked on other devices, blocked if weaker), while normal apps allow `passkey`/`password+app` and otherwise ask (except `password+sms` on a managed device, which is allowed).

### First 20 Sign-Ins in `sign_ins.csv`

| # | Time | Account | App | Method | Device (Managed) | Country / Proto / Result | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `2026-11-02 02:01:00` | `svc-backup` | `Admin Portal` | `password` | `server` (`yes`) | `India` / `modern` / `success` | **allow** |
| 2 | `2026-11-02 06:02:11` | `GCL080` | `Mail` | `password` | `SHARED-6` (`yes`) | `India` / `modern` / `success` | **ask** |
| 3 | `2026-11-02 06:02:22` | `GCL104` | `Roster` | `password+sms` | `D-104` (`no`) | `India` / `modern` / `success` | **ask** |
| 4 | `2026-11-02 06:02:26` | `GCL111` | `Mail` | `password+sms` | `D-111` (`no`) | `India` / `modern` / `success` | **ask** |
| 5 | `2026-11-02 06:03:06` | `GCL130` | `Mail` | `password` | `D-130` (`no`) | `India` / `modern` / `success` | **ask** |
| 6 | `2026-11-02 06:03:35` | `GCL088` | `Roster` | `password+sms` | `SHARED-6` (`yes`) | `India` / `modern` / `success` | **allow** |
| 7 | `2026-11-02 06:04:48` | `GCL141` | `Bus Tracking` | `password+sms` | `SHARED-6` (`yes`) | `India` / `modern` / `success` | **allow** |
| 8 | `2026-11-02 06:05:17` | `GCL028` | `Mail` | `password+sms` | `D-028` (`yes`) | `India` / `modern` / `success` | **allow** |
| 9 | `2026-11-02 06:06:33` | `GCL051` | `Booking Console` | `password+sms` | `D-051` (`yes`) | `India` / `modern` / `success` | **allow** |
| 10 | `2026-11-02 06:10:58` | `GCL142` | `Mail` | `password+app` | `D-142` (`no`) | `India` / `modern` / `success` | **allow** |
| 11 | `2026-11-02 06:11:41` | `GCL048` | `Mail` | `password` | `D-048` (`yes`) | `India` / `modern` / `success` | **ask** |
| 12 | `2026-11-02 06:12:36` | `GCL092` | `Roster` | `password` | `SHARED-6` (`yes`) | `India` / `modern` / `failed` | **ask** |
| 13 | `2026-11-02 06:13:16` | `GCL092` | `Roster` | `password` | `SHARED-6` (`yes`) | `India` / `modern` / `success` | **ask** |
| 14 | `2026-11-02 06:18:03` | `GCL024` | `Booking Console` | `password+sms` | `D-024` (`yes`) | `India` / `modern` / `success` | **allow** |
| 15 | `2026-11-02 06:18:17` | `GCL136` | `Roster` | `password` | `D-136` (`no`) | `India` / `modern` / `success` | **ask** |
| 16 | `2026-11-02 06:20:43` | `GCL138` | `Mail` | `password` | `D-138` (`no`) | `India` / `modern` / `success` | **ask** |
| 17 | `2026-11-02 06:21:34` | `GCL093` | `Roster` | `password` | `D-093` (`no`) | `India` / `modern` / `success` | **ask** |
| 18 | `2026-11-02 06:25:37` | `GCL088` | `Mail` | `password+sms` | `SHARED-6` (`yes`) | `India` / `modern` / `success` | **allow** |
| 19 | `2026-11-02 06:26:11` | `GCL022` | `Booking Console` | `password` | `D-022` (`yes`) | `India` / `modern` / `success` | **ask** |
| 20 | `2026-11-02 06:28:07` | `GCL041` | `Mail` | `password` | `D-041` (`no`) | `India` / `modern` / `success` | **ask** |

**Was a normal worker blocked by mistake?** No normal worker was blocked in these first 20 rows (`allow` = 7, `ask` = 13, `block` = 0).

## Step 7: Help Page for Bus Drivers and Counter Staff

* **What changes:** When you sign in to work apps (`Roster`, `Bus Tracking`, `Booking Console`, `Mail`), you will enter your password and complete one extra quick check.
* **Shared computers:** Always log out when you finish your turn or step away from a shared computer.
* **No smartphone?** Use your printed one-time codes (or approved method) and keep your code sheet in a safe place without sharing it.
* **Lost or changed phone:** Tell your supervisor and contact the IT Help Desk right away so they can help reset your second step safely. Never share your password or codes with anyone.

## Step 8: Four-Week Rollout Plan

* **Week 1:** Start with **IT** and **Finance** (set up second steps and test sign-ins). **Stop if** critical finance or admin sign-ins fail or lock staff out.
* **Week 2:** Start **Call centre** and **Head office** (enable second-step prompts and assist staff setup). **Stop if** login errors or help desk calls jump sharply.
* **Week 3:** Start **Depots** (shared computers and printed/QR second steps across shifts). **Stop if** depot shift or dispatch sign-ins are blocked.
* **Week 4:** Turn on full enforcement across remaining staff and review any issues. **Stop if** any team is locked out of shift work without a quick fix.

```

```
