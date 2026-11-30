# Chapter 7: Talking Without Shouting: Interfaces, Event Dispatchers, and Casts

Files for *Chapter 7* of *Unreal Engine 5 Blueprint Scripting for Beginners*.

## Downloads

| Download | What it is |
|---|---|
| [TrainingFacility_Chapter07_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-07/TrainingFacility_Chapter07_End.zip) | The project exactly as it is at the end of this chapter |
| [TrainingFacility_Chapter07_Challenge.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-07/TrainingFacility_Chapter07_Challenge.zip) | The end-of-chapter project plus one solution to the chapter's challenge |

Unzip, then double-click `TrainingFacility/TrainingFacility.uproject`. It opens in Unreal Engine 5.8 on the `L_Facility58` level.
Both downloads include the Third Person template content, so nothing else is needed.

## What this chapter covers

- Knowing who you're talking to
- Pinning a notice on the board with Blueprint Interfaces
- Announcing news with event dispatchers
- Choosing the right conversation

## Assets added in this chapter

All of the book's own assets live in `Content/Facility`, exactly as in the book's screenshots.

| Asset | What it is |
|---|---|
| `/Game/Facility/Blueprints/BPI_Interactable` | the interface every usable object implements: Interact(Instigator) and GetInteractionText() returning Text |
| `/Game/Facility/Blueprints/BP_FacilitySupervisor` | the facility's rule-keeper: the OnTaskStateChanged(TaskId, Completed) dispatcher and a ReportTask function |
| `/Game/Facility/Blueprints/BP_TaskLamp` | a status lamp that binds to the Supervisor with Create Event and turns green when its task completes |
| `/Game/Facility/Blueprints/BP_PowerSwitch` | updated: implements BPI_Interactable and reports the Power task to the Supervisor |
| `/Game/Facility/Blueprints/BP_FacilityDoor` | updated: implements BPI_Interactable; Door B binds to the Supervisor and follows its PowerTaskId |
| `/Game/Facility/Blueprints/BP_AccessToken` | updated: implements BPI_Interactable and reports the Token task when collected |
| `/Game/Facility/Blueprints/BP_FacilityCharacter` | updated: sends Interact and GetInteractionText interface messages instead of casting |

Assets from earlier chapters are included too. Starting this chapter without the previous one? Use [TrainingFacility_Chapter06_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-06/TrainingFacility_Chapter06_End.zip) from the [Chapter06](../Chapter06) folder.

## Testing checklist (from the book)

Run through these checks:

1. Play. Look at the switch, Door A, Door B, and `TokenA` in turn. Each shows its own prompt: *Throw the power switch*, *Check the door*, or *Pick up the token*.
2. Press E on Door B. It prints *This door needs power. Find the power switch.*
3. Press E on Door A. It prints *This door opens with its access token.*
4. Press E on `TokenA`. The token disappears, and the Supervisor prints *Supervisor: task Token reported*. Walk into Door A; it opens.
5. Press E on the switch. The lever swings up, its light turns green, and the Supervisor prints *Supervisor: task Power reported*. At the same moment, the task lamp turns green.
6. Walk into Door B. It swings open.
7. Open the Size Map of `BP_FacilityCharacter` again. The column for `BP_PowerSwitch` has gone, as *Figure 7.21* shows. The title bar now reads *57 total assets*, and the total drops to 16.4 MiB. The character now depends only on the small interface asset and its input action.

## Challenge

The facility wants a siren that sounds when the power comes back. Add it as a third listener, keeping `BP_PowerSwitch` and the Supervisor closed.

**Hints:**

- Duplicate `BP_TaskLamp` as a starting point, or build a new **Actor** Blueprint named `BP_TaskSiren` with the same `TaskId` and `Supervisor` variables and the same **BeginPlay** subscription.
- In its `HandleTaskChange` function, replace **Set Light Color** with **Play Sound at Location**, using **Get Actor Location** for the **Location**. Any short sound works.
- Place it next to the task lamp and play. Throw the switch: the lamp, the door, and the siren all react to one report.

**About the solution:** Adds `BP_TaskSiren`, placed at `-350, -1450, 0`: a copy of the task lamp's listener whose `HandleTaskChange` plays a sound with **Play Sound at Location** when the Power task completes. `BP_PowerSwitch` and the Supervisor are unchanged.

## Figures in this chapter

- Figure 7.1 – The Size Map of BP_FacilityCharacter with the cast in place
- Figure 7.2 – BPI_Interactable with its Interact function and Instigator input
- Figure 7.3 – BP_PowerSwitch implements BPI_Interactable
- Figure 7.4 – The interface's functions in My Blueprint: GetInteractionText is a function and Interact is an event
- Figure 7.5 – Event Interact calls the switch's own Activate event
- Figure 7.6 – The switch's GetInteractionText returns its prompt
- Figure 7.7 – The door answers Interact with advice
- Figure 7.8 – The token answers Interact by collecting itself
- Figure 7.9 – Checking whether the focused actor implements BPI_Interactable
- Figure 7.10 – Asking the focused actor for its own prompt
- Figure 7.11 – Pressing E sends Interact to the focused actor
- Figure 7.12 – Door A shows its own prompt
- Figure 7.13 – The OnTaskStateChanged dispatcher and its two inputs
- Figure 7.14 – ReportTask calls the dispatcher
- Figure 7.15 – The switch finds the Supervisor when the game starts
- Figure 7.16 – The switch reports the Power task to the Supervisor
- Figure 7.17 – HandlePowerTask follows the door's own power task
- Figure 7.18 – Door B subscribes HandlePowerTask to the dispatcher
- Figure 7.19 – Door B unsubscribes when it leaves the game
- Figure 7.20 – One report, two listeners: Door B opens and the lamp turns green
- Figure 7.21 – The character's Size Map after replacing the cast with interface messages

---
[All chapters](../README.md)
