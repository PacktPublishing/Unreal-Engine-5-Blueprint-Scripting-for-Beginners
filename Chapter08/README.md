# Chapter 8: The Rules of the Facility: Game Framework, Enums, Score, and Countdown

Files for *Chapter 8* of *Unreal Engine 5 Blueprint Scripting for Beginners*.

## Downloads

| Download | What it is |
|---|---|
| [TrainingFacility_Chapter08_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-08/TrainingFacility_Chapter08_End.zip) | The project exactly as it is at the end of this chapter |
| [TrainingFacility_Chapter08_Challenge.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-08/TrainingFacility_Chapter08_Challenge.zip) | The end-of-chapter project plus one solution to the chapter's challenge |

Unzip, then double-click `TrainingFacility/TrainingFacility.uproject`. It opens in Unreal Engine 5.8 on the `L_Facility58` level.
Both downloads include the Third Person template content, so nothing else is needed.

## What this chapter covers

- Deciding where the rules live
- Naming states with enums and grouping data with structs
- Running the clock and keeping score
- Passing, failing, and trying again

## Assets added in this chapter

All of the book's own assets live in `Content/Facility`, exactly as in the book's screenshots.

| Asset | What it is |
|---|---|
| `/Game/Facility/Data/E_MissionState` | the mission's states: NotStarted, InProgress, Succeeded, Failed |
| `/Game/Facility/Data/E_ObjectiveId` | the three objectives: Token, Power, Exit |
| `/Game/Facility/Data/S_ObjectiveInfo` | one objective: Id, Title, Points, Completed |
| `/Game/Facility/Blueprints/BP_FacilitySupervisor` | updated: three ordered objectives, a 180 s countdown, score with a time bonus, success and failure, and the OnMissionStateChanged, OnScoreChanged and OnTimeChanged dispatchers |
| `/Game/Facility/Blueprints/BP_ExitZone` | the exit pad behind Door B; reports to the Supervisor through the game mode |
| `/Game/Facility/Blueprints/BP_FacilityGameMode` | updated: holds a reference to the Supervisor |
| `/Game/Facility/Blueprints/BP_FacilityPlayerController` | updated: R restarts the level with Open Level |
| `/Game/Facility/Input/IA_Restart` | the restart action, mapped to R in IMC_Facility |

Assets from earlier chapters are included too. Starting this chapter without the previous one? Use [TrainingFacility_Chapter07_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-07/TrainingFacility_Chapter07_End.zip) from the [Chapter07](../Chapter07) folder.

## Testing checklist (from the book)

Run through these checks:

1. Play. The message *Mission started. Complete all three objectives!* appears, and the clock line starts counting down from 180.
2. Before doing anything else, walk around Door B to the exit pad behind it. The Supervisor prints *Finish your other objectives first, then come back to the exit.*
3. Collect `TokenA`. The Supervisor prints *Objective complete: Collect the access token (+100)*, and the score reads 100.
4. Throw the power switch. The Supervisor prints *Objective complete: Restore the power (+100)*.
5. Walk through Door B to the exit pad. The Supervisor prints *Objective complete: Reach the exit (+100)* and *Mission complete! Final score:* followed by your total, as shown in *Figure 8.21*. The trainee stops moving, and the clock stops.
6. Press **R**. The level reloads, the score returns to 0, and the clock starts again from 180.
7. Select `BP_FacilitySupervisor` in the level and set **Time Limit** to `12`. Play and wait. At zero, the Supervisor prints *Time's up. Mission failed. Press R to try again.*, as shown in *Figure 8.22*, and the trainee stops moving. Set **Time Limit** back to `180` afterwards.

## Challenge

In *Chapter 10*, an alarm will catch trainees who wander into the patrol bot's path. Get the rules ready for it now: build a way to take seconds off the clock.

**Hints:**

- Add a function named `ApplyTimePenalty` with an **Integer** input named `Seconds`. Subtract it from `RemainingTime`, clamp the result between `0` and `TimeLimit`, and call `OnTimeChanged`.
- Print a short message such as `Penalty! -20 s` so the trainee knows what happened.
- To test it before the alarm exists, add a **Delay** of `3` seconds after **Start Mission** in **BeginPlay**, followed by **Apply Time Penalty** with **Seconds** `20`. Three seconds into the mission, the clock should drop by 20.

**About the solution:** `BP_FacilitySupervisor` gains an `ApplyTimePenalty(Seconds)` function that subtracts from `RemainingTime`, clamps it between 0 and `TimeLimit`, calls `OnTimeChanged` and prints *Penalty! -20 s*. A 3-second **Delay** after **Start Mission** calls it with 20 to test it; Chapter 10 wires it to the alarm.

## Figures in this chapter

- Figure 8.1 – The mission's four states and what moves it between them
- Figure 8.2 – E_MissionState and its four values
- Figure 8.3 – SetMissionState stores the state, announces it, and switches on it
- Figure 8.4 – A message for success and a message for failure
- Figure 8.5 – S_ObjectiveInfo and its four members
- Figure 8.6 – The Supervisor's mission variables and the first objective
- Figure 8.7 – Reading the objective and checking that it is still open
- Figure 8.8 – Writing a completed copy back into the array
- Figure 8.9 – Adding the points and announcing the new score
- Figure 8.10 – Switch on Name turns each task into an objective
- Figure 8.11 – The Supervisor registers itself with the game mode
- Figure 8.12 – StartMission fills the clock and starts the timer
- Figure 8.13 – TickClock takes a second off and announces the time
- Figure 8.14 – Showing the clock and failing at zero
- Figure 8.15 – EndMission stops the clock, records the result, and freezes the trainee
- Figure 8.16 – ReadyForExit looks for any open objective other than Exit
- Figure 8.17 – The exit zone asks the game mode for the Supervisor
- Figure 8.18 – ReachExit first checks the other objectives
- Figure 8.19 – Completing Exit, adding the time bonus, and succeeding
- Figure 8.20 – Pressing R reloads the facility
- Figure 8.21 – Mission complete, with the time bonus in the final score
- Figure 8.22 – Time's up: the mission fails

---
[All chapters](../README.md)
