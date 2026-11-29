# Chapter 5: Counting Without Tick: Arrays, Loops, and Timers

Files for *Chapter 5* of *Unreal Engine 5 Blueprint Scripting for Beginners*.

## Downloads

| Download | What it is |
|---|---|
| [TrainingFacility_Chapter05_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-05/TrainingFacility_Chapter05_End.zip) | The project exactly as it is at the end of this chapter |
| [TrainingFacility_Chapter05_Challenge.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-05/TrainingFacility_Chapter05_Challenge.zip) | The end-of-chapter project plus one solution to the chapter's challenge |

Unzip, then double-click `TrainingFacility/TrainingFacility.uproject`. It opens in Unreal Engine 5.8 on the `L_Facility58` level.
Both downloads include the Third Person template content, so nothing else is needed.

## What this chapter covers

- Lining things up in arrays
- Waiting politely with timers
- Keeping score of which checkpoint fired
- Defending against double triggers and missing references

## Assets added in this chapter

All of the book's own assets live in `Content/Facility`, exactly as in the book's screenshots.

| Asset | What it is |
|---|---|
| `/Game/Facility/Blueprints/BP_Checkpoint` | a numbered floor pad that reports to its run when the trainee steps on it |
| `/Game/Facility/Blueprints/BP_CheckpointRun` | a checkpoint course: an array of pads in order, a 30-second timer, and progress messages |

Assets from earlier chapters are included too. Starting this chapter without the previous one? Use [TrainingFacility_Chapter04_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-04/TrainingFacility_Chapter04_End.zip) from the [Chapter04](../Chapter04) folder.

## Testing checklist (from the book)

Run through these checks:

1. Play. The pads read 1, 2, and 3 from left to right, and the sign reads *Step on pad 1*.
2. Step on pad 2 first. The run prints *Out of order! Go to checkpoint 1*, and the clock doesn't start.
3. Step on pad 1. The run prints *Checkpoint 1 of 3*, and a second later the sign starts counting down.
4. Step on pad 1 again. Nothing happens.
5. Step on pad 2. The run prints *Checkpoint 2 of 3*.
6. Step on pad 3. The run prints *Checkpoint 3 of 3* and *Run complete!*, and the sign stops counting and says so.
7. Stop, play again, step on pad 1, and wait. When the sign reaches *Time left: 0*, the run prints *Time's up!*, and the sign stays at 0.

## Challenge

When time runs out, the run prints *Time's up!*, but the trainee can still finish the course and earn *Run complete!* with no time left. Make the run reset itself instead: the sign returns to *Step on pad 1*, the clock refills, and the trainee can start again from pad 1.

**Hints:**

- Build a custom event named `ResetRun` and call it after *Time's up!*.
- Reset means `NextIndex` back to `0`, `TimeLeft` back to `TimeLimit`, and the sign's text back to its start.
- The **Do Once** in `StartRun` has already fired. Connect `ResetRun` to its **Reset** pin, or the clock will never start again.

**About the solution:** `BP_CheckpointRun` gains a `ResetRun` custom event, called after *Time's up!*: it sets `NextIndex` to 0, refills `TimeLeft` from `TimeLimit`, puts *Step on pad 1* back on the sign, and fires the **Reset** pin of the **Do Once** in `StartRun`.

## Figures in this chapter

- Figure 5.1 – BP_Checkpoint's components: the pad, its trigger, and the number text
- Figure 5.2 – The ShowNumber function
- Figure 5.3 – The container menu next to the variable type
- Figure 5.4 – BP_CheckpointRun's variables in the Run category
- Figure 5.5 – The run's Checkpoints array, filled in the Details panel
- Figure 5.6 – Numbering every pad with For Each Loop
- Figure 5.7 – The pads number themselves when the game starts
- Figure 5.8 – StartRun starts a looping timer that calls TickDown
- Figure 5.9 – TickDown counts down, updates the sign, and stops at zero
- Figure 5.10 – FinishRun stops the clock and celebrates
- Figure 5.11 – The whole ReportCheckpoint function
- Figure 5.12 – Comparing the pad's position in the array with NextIndex
- Figure 5.13 – The in-order branch
- Figure 5.14 – The out-of-order branch
- Figure 5.15 – BP_Checkpoint reports to the run
- Figure 5.16 – The planted bug: the array lists the pads as 1, 3, 2
- Figure 5.17 – The bug reproduced: the middle pad shows 3 and complains
- Figure 5.18 – Progress messages and the countdown on the sign
- Figure 5.19 – A finished run

---
[All chapters](../README.md)
