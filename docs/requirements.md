# Requirements (rough draft)

[日本語](ja/requirements.md)

A rough draft that the owner of the repository accepted on 2026-12-30 ([D-4](decisions/D-4.md), in Japanese). [Decided] is what the owner decided, and [guess] is what nobody has checked yet. The owner accepted a draft: a [guess] or a provisional number is not known to be right until the sample made by hand has shown it. No code is written until the owner has seen the sample made by hand and decided to go on ([D-2 of reelweave-core](https://github.com/sa-kei728/reelweave-core/blob/main/docs/decisions/D-2.md), in Japanese).

## Concept

| No. | Point | Answer for now |
|---|---|---|
| 1 | People | [Guess] Somebody who makes videos out of long recordings uses it. The other parts of reelweave receive the result |
| 2 | Value | [Guess] They get to the places worth seeing without watching the whole recording again. Today they search in fast forward |
| 3 | Good and bad | None yet. The scenes that the maker of the sample picks by hand become the good examples |
| 4 | Field | What is important differs for each subject, so the plan of the subject decides it. [Decided] The first subject is DDR, for people who do not play it ([plan](https://github.com/sa-kei728/reelweave-research/blob/main/plans/ddr.md), in Japanese) |
| 5 | Material | Not checked yet. There is no recording yet |
| 6 | Judge | [Guess] The owner of the repository compares the list of signals with the scenes picked by hand |
| 7 | Largest risk | [Guess] Searching for scenes is no trouble in the first place. Then this is not the first part to build. The time spent on searching, noted while the sample is made, shows it |

## How far it gets without knowledge of the subject

The plan guesses that "intense movement that anybody can see" is the event with the most weight. This part can tell only that something in the picture moved a lot, and not what that means.

| Level | What it can give | Limit |
|---|---|---|
| A. Only sound and picture | Volume, silence, size of the change in the picture, and sections with much movement within the recording | [Guess] It cannot tell the movement of a person from a shaking camera, lighting, or the screen of a game in the recording |
| B. A person names the area to look at | Size of the change within that area only | [Guess] It cannot tell a person from other moving things in the same area. The area is wrong when the camera moves |
| C. An existing tool finds the body of a person | Size of the movement of the person, and the speed of repetition | [Guess] It often fails in the dark, when a part of the body is hidden, and in fast movement. Nobody has looked for a tool yet |
| D. Not given by this part | What a movement means, whether it succeeded, and the weight of an event | The part for the subject reads the signals and adds these |

- Start with A and B. Think about C only when the sample shows that B is not enough.
- "Much movement" is the result of a comparison within one recording. Something is always picked, also when nothing happens in the recording. It cannot be compared with another recording.

## Requirements

A number marked "provisional" was not measured. The recording of the sample decides it.

| ID | Requirement | Reason | Priority |
|---|---|---|---|
| REQ-001 | For each piece of footage, give the volume every 1 s (provisional) | It is the base for comparing quiet and loud places | Must |
| REQ-002 | When the sound stays below a set volume for 2 s (provisional) or longer, give a section of silence with its start and end | Needed to skip empty parts, and for use on its own | Must |
| REQ-003 | For each piece of footage, give the size of the change in the picture every 1 s (provisional) | It is the base for finding movement | Must |
| REQ-004 | Give the places where the change in the picture is in the top 10% (provisional) of the recording as sections with much movement | [Guess] They are candidates for "intense movement that anybody can see" | Must |
| REQ-005 | When an area of the picture is named, measure the change only within it | [Guess] When the screen of a game in the recording keeps moving, the movement of the person is lost in the change of the whole picture | Should |
| REQ-006 | Give every signal a certainty | Whoever uses it can decide how far to trust it | Must |
| REQ-007 | When sound or picture cannot be read, say what could not be read in which footage | Otherwise nobody can tell whether nothing was found or nothing was examined | Must |
| REQ-008 | Leave the weight of a signal empty | What a big event is differs for each subject | Must |
| REQ-009 | This repository does not have to change for the kinds of signals that the part for a subject adds | The common parts stay as they are when subjects are added | Must |
| REQ-010 | Finish in less time than the length of the recording (provisional) | For a long recording, it is useless when it is slower than watching | Should |
| REQ-011 | Give every signal the method and the threshold used | When a result looks wrong, a person can trace the cause | Must |
| REQ-012 | Do not give a place where sound or picture could not be read as silence or as no movement | Taking an unreadable place for an empty one throws away scenes that are needed | Must |

- Certainty says how likely it is right, and not how important it is. How to set it for a value that is only measured (REQ-001, REQ-003) is not decided yet.
- Times are seconds of the original footage. The [shape of the data](https://github.com/sa-kei728/reelweave-core/blob/main/docs/data.md) in `reelweave-core` defines the items.
- REQ-009 rewords "Make it possible to add ways of detection for each subject later" of the README. Ways of detection are not plugged into this part. The part for the subject adds its own signals.
- Transcription is not part of what is built first. Whether the sample used speech decides whether it is needed.

## What to check with the sample made by hand

| To check | What to look at | What the result decides |
|---|---|---|
| 1. Was it trouble to search for scenes? | The time spent on searching, and the time of the whole work | Whether to build this part first |
| 2. Do the scenes picked by hand match the places with much change in the picture? | The times of the picked scenes | Whether REQ-004 stays |
| 3. What made a scene feel "intense"? | The reason in a few words, such as size, speed, or sound | Which kinds of signals are needed |
| 4. Is the whole picture enough, or does the area have to be smaller? | Check 2 for the whole picture and for the area of the person | The priority of REQ-005, and whether to go on to C |
| 5. Why were wrong places picked? | A shaking camera, lighting, other people, and so on | How to set the certainty |
| 6. Did volume and silence help to find scenes? | [Guess] There is hardly any silence in a recording from a loud place | The priority of REQ-001 and REQ-002 |

The maker of the sample only has to note the times of the picked scenes, the reason in a few words, and the time spent on searching. The rest is checked later with these notes and the recording.

## Not decided yet

| To decide | How to decide it |
|---|---|
| The provisional numbers, and the volume that counts as silence | Measure the recording of the sample |
| How to express the certainty, also for a value that is only measured | Look at the result of check 5 of the sample, and follow the shape in core |
| How the area to look at is passed on | When REQ-005 is going to be built. If it belongs in the list of footage, open an issue in core |
| What an existing tool can do | The research "Existing tools" of reelweave-research |

## Indicators (2026-12-30)

These numbers are only about the writing, and do not prove that the requirements are right. No feature exists yet, so there is nothing to count for acceptance conditions and tests.

| Indicator | Count |
|---|---|
| Settled points of the seven of the concept | 0. Point 4 is settled in part |
| Requirements with a reason | 12 / 12 |
| Requirements with one demand | 12 / 12 |
| Requirements that can pass or fail | 12 / 12 |
| Provisional numbers that say how they are decided | 5 / 5 |
| The nine quality characteristics, and the table of what goes wrong | Not counted. To be done after the first feature is chosen |
| Open contradictions | 0. Compared with the README, the shape of the data in core, and the plan |
