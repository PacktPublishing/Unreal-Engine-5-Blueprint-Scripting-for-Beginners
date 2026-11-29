# Unreal Engine 5 Blueprint Scripting for Beginners

This is the code repository for the book, published by Packt.

Throughout the book you build **Training Facility 5.8**, one Unreal Engine 5.8 project that grows chapter by chapter.

## How this repository is organized

The repository has three parts: the finished project, one folder per chapter, and the downloadable save points.

```
Unreal-Engine-5-Blueprint-Scripting-for-Beginners/
├── README.md            this file
├── LICENSE
├── TrainingFacility/    the complete project, as it is at the end of the book
│   ├── TrainingFacility.uproject
│   ├── Config/          project settings (game mode, maps, input, packaging)
│   └── Content/
│       ├── Facility/    everything you build in the book (see the table below)
│       ├── ThirdPerson/ Characters/ Input/ LevelPrototyping/
│       │                the Third Person template's own content, left untouched
│       └── __ExternalActors__/ __ExternalObjects__/
│                        the level's actors, saved one file per actor by Unreal
├── Chapter01/README.md  one folder per chapter: downloads, the assets it adds,
├── ...                  its figures, and its challenge
└── Chapter13/README.md
```

### The save points (GitHub Releases)

Each chapter has a release, tagged `chapter-01` to `chapter-13`, under **Releases** on the right of this page. Each release has two zips:

- `TrainingFacility_ChapterNN_End.zip`: the project exactly as it is at the end of that chapter. Use it to check your work, or to start the next chapter.
- `TrainingFacility_ChapterNN_Challenge.zip`: the same project plus one solution to that chapter's challenge.

*Chapter 12* has a third zip, `TrainingFacility_Chapter12_Start.zip`: the project with the five planted bugs that the chapter teaches you to find.

Every zip is a complete project, including the Third Person template content. Unzip it and double-click `TrainingFacility.uproject`. It opens in Unreal Engine 5.8 on the `L_Facility58` level.

### What's in Content/Facility

| Folder | What it holds | Prefixes |
|---|---|---|
| `Maps` | `L_Facility58`, the facility level (a copy of the template level) | `L_` |
| `Blueprints` | lamps, doors, tokens, switches, crates, checkpoints, the character, controller, game mode, game instance, and the Supervisor | `BP_`, `BPI_` |
| `AI` | Kismet, the patrol bot, and its AI controller | `BP_`, `AIC_` |
| `Data` | enums, structs, the objectives data table, and the save game class | `E_`, `S_`, `DT_`, `SG_` |
| `Input` | Enhanced Input actions and the facility's mapping context | `IA_`, `IMC_` |
| `UI` | the interaction prompt, the HUD, and the start, pause, and results screens | `WBP_` |
| `Materials` | the lamp material and Kismet's material instances | `M_`, `MI_` |

### Getting the files

- **To follow the book**, download the zip for the chapter you're on from its folder below. Nothing else is needed.
- **To browse the finished project**, clone this repository or use **Code | Download ZIP**, then open `TrainingFacility/TrainingFacility.uproject`.

The repository holds only source files. Unreal creates `Saved`, `Intermediate`, and `DerivedDataCache` the first time you open the project, and the first launch spends a few minutes compiling shaders.

## Chapters

| Folder | Chapter | Downloads |
|---|---|---|
| [Chapter01](Chapter01) | Let There Be Light: Your First Blueprint in Unreal Engine 5 | [End](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-01/TrainingFacility_Chapter01_End.zip) · [Challenge](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-01/TrainingFacility_Chapter01_Challenge.zip) |
| [Chapter02](Chapter02) | Doors That Make Decisions: Events, Variables, and Branches | [End](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-02/TrainingFacility_Chapter02_End.zip) · [Challenge](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-02/TrainingFacility_Chapter02_Challenge.zip) |
| [Chapter03](Chapter03) | One Token, Many Doors: Functions, Custom Events, and Configurable Actors | [End](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-03/TrainingFacility_Chapter03_End.zip) · [Challenge](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-03/TrainingFacility_Chapter03_Challenge.zip) |
| [Chapter04](Chapter04) | Nudge, Spin, Spawn: Vectors, Transforms, and Physics | [End](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-04/TrainingFacility_Chapter04_End.zip) · [Challenge](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-04/TrainingFacility_Chapter04_Challenge.zip) |
| [Chapter05](Chapter05) | Counting Without Tick: Arrays, Loops, and Timers | [End](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-05/TrainingFacility_Chapter05_End.zip) · [Challenge](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-05/TrainingFacility_Chapter05_Challenge.zip) |
| [Chapter06](Chapter06) | Press E to Interact: Enhanced Input and Line Traces | [End](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-06/TrainingFacility_Chapter06_End.zip) · [Challenge](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-06/TrainingFacility_Chapter06_Challenge.zip) |
| [Chapter07](Chapter07) | Talking Without Shouting: Interfaces, Event Dispatchers, and Casts | [End](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-07/TrainingFacility_Chapter07_End.zip) · [Challenge](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-07/TrainingFacility_Chapter07_Challenge.zip) |
| [Chapter08](Chapter08) | The Rules of the Facility: Game Framework, Enums, Score, and Countdown | [End](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-08/TrainingFacility_Chapter08_End.zip) · [Challenge](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-08/TrainingFacility_Chapter08_Challenge.zip) |
| [Chapter09](Chapter09) | Heads Up!: Prompts, HUDs, and Overlays with UMG | [End](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-09/TrainingFacility_Chapter09_End.zip) · [Challenge](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-09/TrainingFacility_Chapter09_Challenge.zip) |
| [Chapter10](Chapter10) | A Bot Called Kismet: Navigation, AI Controllers, and Alarm Reactions | [End](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-10/TrainingFacility_Chapter10_End.zip) · [Challenge](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-10/TrainingFacility_Chapter10_Challenge.zip) |
| [Chapter11](Chapter11) | Writing It Down: SaveGame, Game Instance, and Data Tables | [End](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-11/TrainingFacility_Chapter11_End.zip) · [Challenge](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-11/TrainingFacility_Chapter11_Challenge.zip) |
| [Chapter12](Chapter12) | Untangling the Spaghetti: Debugging and Profiling Blueprints | [End](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-12/TrainingFacility_Chapter12_End.zip) · [Challenge](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-12/TrainingFacility_Chapter12_Challenge.zip) · [Start](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-12/TrainingFacility_Chapter12_Start.zip) |
| [Chapter13](Chapter13) | Lights Out, Build Out: Testing and Packaging for Windows | [End](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-13/TrainingFacility_Chapter13_End.zip) · [Challenge](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-13/TrainingFacility_Chapter13_Challenge.zip) |

## Software

| Software | Operating system |
|---|---|
| Unreal Engine 5.8 (verified on 5.9) | Windows 10 or 11, 64-bit |

No programming experience or C++ compiler is needed for the chapters.
