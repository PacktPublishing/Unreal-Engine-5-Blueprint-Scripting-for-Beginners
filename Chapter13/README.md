# Chapter 13: Lights Out, Build Out: Testing and Packaging for Windows

Files for *Chapter 13* of *Unreal Engine 5 Blueprint Scripting for Beginners*.

## Downloads

| Download | What it is |
|---|---|
| [TrainingFacility_Chapter13_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-13/TrainingFacility_Chapter13_End.zip) | The project exactly as it is at the end of this chapter |
| [TrainingFacility_Chapter13_Challenge.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-13/TrainingFacility_Chapter13_Challenge.zip) | The end-of-chapter project plus one solution to the chapter's challenge |

Unzip, then double-click `TrainingFacility/TrainingFacility.uproject`. It opens in Unreal Engine 5.8 on the `L_Facility58` level.
Both downloads include the Third Person template content, so nothing else is needed.

## What this chapter covers

- Walking the final inspection
- Setting the facility's front door
- Packaging for Windows
- Smoke-testing outside the editor and planning what's next

## Assets added in this chapter

All of the book's own assets live in `Content/Facility`, exactly as in the book's screenshots.

| Asset | What it is |
|---|---|
| `/Game/Facility/UI/WBP_Overlay` | updated: a Quit button on the results screen; On Clicked calls Quit Game with Get Owning Player |

Assets from earlier chapters are included too. Starting this chapter without the previous one? Use [TrainingFacility_Chapter12_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-12/TrainingFacility_Chapter12_End.zip) from the [Chapter12](../Chapter12) folder.

## Challenge

Package a **Development** build of the facility next to your Shipping build, and compare them.

**Hints:**

- On the **Packaging** page, set **Build Configuration** to **Development**, or choose **Development** in the **Platforms | Package Project** submenu, and package to a different folder.
- Compare the size of the two `Windows` folders.
- Run the Development build and press the **`** key. Try `stat fps`. Then try the same key in the Shipping build.
- Check the Development build's log in `%LOCALAPPDATA%\TrainingFacility\Saved\Logs`, and compare how much it records.

**About the solution:** The same project as Chapter 13 End, with **Project Settings | Packaging | Build Configuration** set to **Development** and **For Distribution** unchecked. Package it to a separate folder to compare its size, console (the **`** key), and log with the Shipping build. The project's description and packaging settings (version 1.0.0.0, Full Rebuild, prerequisites, `L_Facility58` as the only map to cook) are in `Config/DefaultGame.ini` in both downloads, and the unused **GameplayStateTree** plugin is removed so the project packages without Visual Studio.

## Figures in this chapter

- Figure 13.1 – The Play options menu, with Standalone Game
- Figure 13.2 – The facility running as a Standalone Game in its own window
- Figure 13.3 – QuitButton on the results screen, about to get its On Clicked event
- Figure 13.4 – On Clicked (QuitButton) calls Quit Game
- Figure 13.5 – The results screen with Restart and Quit
- Figure 13.6 – Unchecking GameplayStateTree, with the restart banner
- Figure 13.7 – Maps & Modes: the game mode, the default maps, and the game instance
- Figure 13.8 – The Description page: name, version, and company
- Figure 13.9 – Platforms | Windows: Editor Splash, Game Splash, and Game Icon
- Figure 13.10 – The Packaging page: Shipping, Full Rebuild, For Distribution, and the prerequisites installer
- Figure 13.11 – L_Facility58 in the list of maps to include
- Figure 13.12 – Platforms | Package Project, with Windows and the project's Shipping setting
- Figure 13.13 – The SDK Not Setup warning
- Figure 13.14 – Packaging messages in the Output Log

---
[All chapters](../README.md)
