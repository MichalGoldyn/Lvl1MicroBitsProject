# Document 初稿

## Group 12 micro:bit Project Documentation
**Leeds January micro:bit project 2027** · Repository: [Lvl1MicroBitsProject](https://github.com/MichalGoldyn/Lvl1MicroBitsProject)

> **Status: initial draft.** Limited to what the 9-slide team deck, the Level 1 brief, the Level 1 Teams chat and the Level 2 team chat confirm. Items marked **TBD** are not yet decided.

### 1. Project overview
A **parking distance assistant** (presentable more generally as a proximity sensor) using two micro:bits: **one fixed** (desk, wall or bay) and **one moving** (acting as the sensor on the car). *Confirmed with Level 1.*

- They exchange radio messages rapidly and time the round trip to estimate the distance between them.
- The accelerometer on the moving micro:bit detects motion and triggers the buzzer; its data can also be used to analyse speed during testing.
- No real or model car is needed; for testing, one micro:bit stays on a desk and the other is moved.
- Code and sensor data go in the existing repo, set up by Michal, with all members invited via university email.
- Known risk (raised by Level 1): round-trip timing may be too coarse to be accurate.
- Extension (agreed as a stretch goal): once one fixed + one moving works, try two moving micro:bits.

### 2. Roles of each micro:bit
- Physical setup: **one fixed unit, one moving unit** (confirmed).
- **Sensor micro:bit(s):** collect sensor readings and transmit them by radio.
- **Server micro:bit:** a *separate* micro:bit that receives the radio readings. The Level 1 brief (§3) requires "a separate micro:bit acting as a server".
- **Client (laptop):** receives the data from the server micro:bit via a serial port, and the data is shared with Level 2 through the repo.
- This matches the team deck's sensor / server / client split (slide 8). Data and other messages sent over radio must be collected and sent consistently.
- How the fixed and moving units map onto these roles: **TBD**

### 3. Communication protocol
- Radio message format: **TBD**
- Radio group number: **TBD**
- Serial format to the laptop / client: **TBD**

### 4. Sensors used

| Need | Approach |
|---|---|
| Distance | Radio round-trip timing between the two micro:bits |
| Motion | Accelerometer on the moving micro:bit (basic motion only; raw readings are noisy) |
| Alert | Buzzer |

### 5. Milestones (14–22 Jan 2027)

| Date | Milestone |
|---|---|
| Thu 14 Jan | Kits collected at Bragg 2.05 (**mandatory**); in-person session on using the micro:bits |
| Fri 15 – Sun 17 Jan | Hardware training and sensor familiarisation (see training note below) |
| Mon 18 Jan | Hardware training complete |
| Tue 19 Jan | Required progress meeting with S.D. Fabiyi, all members of both teams (**mandatory**; in person or live on Teams); radio prototype in the repo |
| Wed 20 Jan | Level 1 progress meeting; accelerometer–buzzer integration started |
| Thu 21 Jan | Integration testing and bug fixes |
| Fri 22 Jan | Final demo (not everyone needs to attend; it can be recorded) |

Progress is tracked with **GitHub issues and Teams**. Timeline confirmed so far by Harry Li and Albert Costea; others yet to reply.

**Training (confirmed with Level 1):** training is **optional**. Level 2 can work through the programming guide with Level 1, or Level 1 can work through it themselves and ask questions in Teams. Michal prefers self-study; Albert has no prior experience and asked for materials to be shared. The course tutorial link has been shared in the Teams chat.

**Attendance:** collecting kits (14 Jan) and the 19 Jan meeting are mandatory. Albert Costea lives about 3 hours away and can join meetings online.

> **⚠ Conflict to resolve:** the team deck still schedules formal hardware training on 15–18 Jan (slide 2) plus an in-person session on 14 Jan (slide 6), while Level 1 has said training is optional. **Recommendation:** revise the deck's training wording to "optional guided walkthrough plus Teams support, by 18 Jan".

### 6. Team and responsibilities

| Level 2 member | Responsibility |
|---|---|
| Yasir Alfhegi | Managing the shared GitHub repo |
| Sian Chin | Communications with Level 1 |
| Taiyler Popat | Reviewing code |
| Ismail Patel | Advising on how to implement their idea; offered optional training |
| Ethan Cheng (Shaofeng Cheng) | Documentation |

| Level 1 member | Role |
|---|---|
| Michal Goldyn | Repository owner |
| Albert Costea | TBD |
| Muhammad | TBD |
| Alan Jubb | TBD |
| Harry Li | TBD |

- Level 2 Shell (GUI or web interface): **TBD**

**Communication:** main channel is a shared Teams group chat with all 5 Level 1s and all Level 2s; ongoing support via Teams chat, with online Teams meetings when needed.

### 7. Meeting-log template
*Working template, not a decision.* Store logs as `docs/meetings/YYYY-MM-DD.md`.

```
# Meeting log: YYYY-MM-DD
- Date/time:            - Location or Teams:
- Attendees (L1):       - Attendees (L2):
## Agenda
## Progress since last meeting
## Decisions
## Action items
| Action | Owner | Due date |
|---|---|---|
## Blockers
## Next meeting
- Date/time:            - Location or Teams:
```
