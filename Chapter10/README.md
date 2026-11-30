# Chapter 10: A Bot Called Kismet: Navigation, AI Controllers, and Alarm Reactions

Files for *Chapter 10* of *Unreal Engine 5 Blueprint Scripting for Beginners*.

## Downloads

| Download | What it is |
|---|---|
| [TrainingFacility_Chapter10_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-10/TrainingFacility_Chapter10_End.zip) | The project exactly as it is at the end of this chapter |
| [TrainingFacility_Chapter10_Challenge.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-10/TrainingFacility_Chapter10_Challenge.zip) | The end-of-chapter project plus one solution to the chapter's challenge |

Unzip, then double-click `TrainingFacility/TrainingFacility.uproject`. It opens in Unreal Engine 5.8 on the `L_Facility58` level.
Both downloads include the Third Person template content, so nothing else is needed.

## What this chapter covers

- Teaching the floor where it can be walked
- Walking the beat with AI MoveTo
- Answering the alarm
- Letting the bot affect the mission

## Assets added in this chapter

All of the book's own assets live in `Content/Facility`, exactly as in the book's screenshots.

| Asset | What it is |
|---|---|
| `/Game/Facility/AI/BP_PatrolBot` | Kismet, the patrol bot: walks a loop of Target Points with AI MoveTo, answers the alarm at running speed with a flashing light, and reports catches |
| `/Game/Facility/AI/AIC_PatrolBot` | Kismet's AI controller; announces each pawn it possesses |
| `/Game/Facility/Blueprints/BP_AlarmSwitch` | an interactable switch that raises the alarm through the Supervisor |
| `/Game/Facility/Materials/MI_PatrolBot_01` | Kismet's orange head-and-legs material (a child of MI_Manny_01_New) |
| `/Game/Facility/Materials/MI_PatrolBot_02` | Kismet's orange torso material (a child of MI_Manny_02_New) |
| `/Game/Facility/Blueprints/BP_FacilitySupervisor` | updated: the OnAlarmRaised dispatcher, RaiseAlarm, ApplyTimePenalty, and ReportCaught with the CatchFails and CatchPenalty settings |
| `/Game/Facility/UI/WBP_Overlay` | updated: the Failed title shows the Supervisor's FailMessage (TIME'S UP or CAUGHT BY KISMET) |
| `/Game/Facility/Maps/L_Facility58` | updated: a Nav Mesh Bounds Volume, four patrol Target Points, Kismet, and the alarm switch |

Assets from earlier chapters are included too. Starting this chapter without the previous one? Use [TrainingFacility_Chapter09_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-09/TrainingFacility_Chapter09_End.zip) from the [Chapter09](../Chapter09) folder.

## Testing checklist (from the book)

Run through these checks:

1. Play. The message `Kismet is online and on patrol` appears, and Kismet walks the square at walking speed, pausing at each corner.
2. Press Enter to start the mission. Kismet carries on with his route; the mission start changes nothing for him.
3. Walk to the alarm switch and press E. The prompt reads *Press E: Sound the alarm*. Kismet's light flashes, the sound plays at his location, and he runs to the switch.
4. Wait ten seconds after the alarm. The light switches off, and Kismet walks back to his route at walking speed.
5. Walk into Kismet's path. When he reaches you, the results screen reads `CAUGHT BY KISMET`.
6. Click **Restart**. The level reloads with Kismet back on his first leg.
7. Select `BP_FacilitySupervisor` in the level, uncheck **Catch Fails**, and play again. A catch now takes 20 seconds off the clock and the mission continues. Check **Catch Fails** again afterwards.

> **Break It on Purpose**
> Select the `NavMeshBoundsVolume` in the level and delete it, then predict what happens before you press Play. Kismet appears, the controller still announces him, and then he stands perfectly still, while `Kismet could not finish the move. Trying again.` appears once a second. **AI MoveTo** finds no navmesh to plan on, so every move fails at once, and the loop retries patiently forever. Press **Ctrl** + **Z** to bring the volume back.

## Challenge

One bot is a guard; two bots are a security team. Add a second patrol, with its own route and its own color, using the same `BP_PatrolBot` class.

**Hints:**

- `PatrolPoints` is already **Instance Editable**, so a second Kismet in the level can have its own list. Place three new Target Points near the checkpoint pads and give them to the second bot.
- Add an **Instance Editable** **Linear Color** variable named `BotTint` to `BP_PatrolBot`.
- In the **Construction Script**, add **Create Dynamic Material Instance** on **Mesh** for **Element Index** `0` and again for `1`, and call **Set Vector Parameter Value** on each with **Parameter Name** `Paint Tint` and `BotTint` as the **Value**. Each bot in the level now shows its own color, even in the editor.
- Both bots answer the alarm, because both bind to the same dispatcher. Watch them race each other to the switch.

When you're ready to go further, Unreal has three bigger tools for AI. **Behavior Trees** with a **Blackboard** organize decisions into a tree of tasks that the AI controller runs. **StateTree** organizes them as states with transitions, much like the mission state machine from *Chapter 8*. **AI Perception** gives a bot senses, such as sight and hearing, so it can notice the trainee on its own. Everything in this chapter, from the navmesh to the controller and AI MoveTo, is the foundation all three build on.

**About the solution:** Adds a second patrol bot, `Kismet2`, with its own three Target Points (`TP_Route1` to `TP_Route3`) near the checkpoint pads. `BP_PatrolBot` gains an **Instance Editable** `BotTint` (Linear Color), applied in the **Construction Script** with **Create Dynamic Material Instance** and **Set Vector Parameter Value** (`Paint Tint`) on both material slots, so each bot shows its own color. Both bots answer the alarm.

## Figures in this chapter

- Figure 10.1 – The Nav Mesh Bounds Volume (selected) and the navmesh shown with P
- Figure 10.2 – Runtime Generation set to Dynamic in Project Settings
- Figure 10.3 – MI_PatrolBot_01 changes only the Paint Tint of Manny's own material
- Figure 10.4 – BP_PatrolBot: the Mannequin in Kismet's colors, with AlertLight and CatchZone
- Figure 10.5 – The Pawn settings: Auto Possess AI and AI Controller Class
- Figure 10.6 – AIC_PatrolBot announces each pawn it possesses
- Figure 10.7 – Kismet in the level, with his four patrol points
- Figure 10.8 – BeginPlay sets the patrol speed, finds the Supervisor, listens for the alarm, and starts the patrol
- Figure 10.9 – Unless the alarm is up, walk to the current patrol point
- Figure 10.10 – Arrive, choose the next point, pause, and repeat; or report the problem and try again
- Figure 10.11 – Kismet on patrol around the center platform
- Figure 10.12 – RaiseAlarm tells every listener where the alarm went off
- Figure 10.13 – Pressing E on the alarm switch raises the alarm at the switch's own location
- Figure 10.14 – HandleAlarm remembers where the alarm is, then calls RunToAlarm
- Figure 10.15 – RunToAlarm: alert, run, flash, sound the alarm, and head for the switch
- Figure 10.16 – StartFlashing switches the light on and toggles it four times a second
- Figure 10.17 – CalmDown stops the flashing, slows Kismet down, and restarts the patrol
- Figure 10.18 – Kismet answers the alarm at running speed, light flashing
- Figure 10.19 – ApplyTimePenalty takes seconds off the clock, never below zero
- Figure 10.20 – ReportCaught: during the mission, a catch either fails it or costs time
- Figure 10.21 – Kismet touches the trainee and reports the catch to the Supervisor
- Figure 10.22 – The Failed title now comes from the Supervisor's FailMessage
- Figure 10.23 – The results screen after a catch
- Figure 10.24 – The Gameplay Debugger on Kismet: his controller and the state of his path

---
[All chapters](../README.md)
