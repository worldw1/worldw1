<p align="center">
  <img src="https://raw.githubusercontent.com/worldw1/worldw1/main/banner.gif" width="100%" alt="worldw1 · Minecraft and web developer" />
</p>

<p align="center">
  <a href="https://worldw1.github.io/worldw1/"><strong>Portfolio ↗</strong></a> &nbsp; · &nbsp; <a href="#work-with-me"><img align="middle" alt="Open for commissions" src="https://img.shields.io/badge/Commissions-Open-81dfc2?style=flat-square&amp;labelColor=19283e" /></a> &nbsp; · &nbsp; Discord <code>assjfjcksnf</code> &nbsp; · &nbsp; <a href="https://github.com/worldw1?tab=repositories">Browse my work ↗</a>
</p>

![I build Minecraft plugins, multiplayer HUDs and community websites](https://raw.githubusercontent.com/worldw1/worldw1/main/intro.gif)

I’m a self-taught developer building Minecraft plugins, client mods and websites for communities. I like working on the details players notice mid-fight, like knowing when their armor is about to break without opening their inventory.

I’ve worked on hundreds of private projects. Here are a few public ones you can download, explore and try on your own server or client.

## Featured project · [Sentinel](https://github.com/worldw1/Sentinel)

[![Latest Sentinel release](https://img.shields.io/github/v/release/worldw1/Sentinel?style=flat-square&label=Release&labelColor=19283e&color=95beff)](https://github.com/worldw1/Sentinel/releases/latest)
[![Release asset downloads](https://img.shields.io/github/downloads/worldw1/Sentinel/total?style=flat-square&label=Asset%20downloads&labelColor=19283e&color=81dfc2)](https://github.com/worldw1/Sentinel/releases)
[![Sentinel build](https://img.shields.io/github/actions/workflow/status/worldw1/Sentinel/release.yml?branch=main&style=flat-square&label=Release%20build&labelColor=19283e&color=95beff)](https://github.com/worldw1/Sentinel/actions/workflows/release.yml)

**A combat anti-cheat for Paper 1.21.11.** I built Sentinel to help moderators investigate fast crystal breaks, anchor sequences and totem swaps. Staff can compare an alert with the player’s ping and server performance before deciding whether to act.

[![Illustration of a player latency spike](https://raw.githubusercontent.com/worldw1/worldw1/main/review.gif)](https://worldw1.github.io/Sentinel/)

<sub>Illustrated example with sample data. Run <code>/sentinel check Alex network</code> to collect ping and tick performance in game.</sub>

Sentinel works alongside GrimAC and supports private Discord alerts, manual checks and optional updates.

[Download Sentinel ↗](https://github.com/worldw1/Sentinel/releases/latest) &nbsp; · &nbsp; [Read the guide](https://worldw1.github.io/Sentinel/) &nbsp; · &nbsp; [View source](https://github.com/worldw1/Sentinel/tree/main/src)

## Minecraft client mods

![Minecraft Java 1.21.11](https://img.shields.io/badge/Minecraft-1.21.11-81dfc2?style=flat-square&labelColor=19283e) ![Fabric client mods](https://img.shields.io/badge/Fabric-Client%20side-95beff?style=flat-square&labelColor=19283e) ![Java 21](https://img.shields.io/badge/Java-21-ffcf72?style=flat-square&labelColor=19283e)

I build small mods that work independently. Pick the ones you want, install [Fabric API](https://modrinth.com/mod/fabric-api/versions?g=1.21.11) and drop the JARs into your instance’s `mods` folder.

### New for exploring and building

| [LensDrift ↗](https://github.com/worldw1/LensDrift) | [MealMeter ↗](https://github.com/worldw1/MealMeter) | [StackSignal ↗](https://github.com/worldw1/StackSignal) |
| :--- | :--- | :--- |
| [![LensDrift animated preview](https://raw.githubusercontent.com/worldw1/worldw1/main/lensdrift.gif)](https://github.com/worldw1/LensDrift/releases/tag/v1.0.0) | [![MealMeter animated preview](https://raw.githubusercontent.com/worldw1/worldw1/main/mealmeter.gif)](https://github.com/worldw1/MealMeter/releases/tag/v1.0.0) | [![StackSignal animated preview](https://raw.githubusercontent.com/worldw1/worldw1/main/stacksignal.gif)](https://github.com/worldw1/StackSignal/releases/tag/v1.0.0) |
| Hold C to zoom smoothly. Scroll to adjust the view. | Preview hunger recovery and estimated saturation before eating. | Check spare blocks before the stack in your hand runs out. |
| [![Download LensDrift](https://img.shields.io/badge/JAR-1.0.0-95beff?style=flat-square&labelColor=19283e)](https://github.com/worldw1/LensDrift/releases/download/v1.0.0/LensDrift-1.0.0.jar) · [Source](https://github.com/worldw1/LensDrift/releases/download/v1.0.0/LensDrift-1.0.0-source.zip) | [![Download MealMeter](https://img.shields.io/badge/JAR-1.0.0-ffcf72?style=flat-square&labelColor=19283e)](https://github.com/worldw1/MealMeter/releases/download/v1.0.0/MealMeter-1.0.0.jar) · [Source](https://github.com/worldw1/MealMeter/releases/download/v1.0.0/MealMeter-1.0.0-source.zip) | [![Download StackSignal](https://img.shields.io/badge/JAR-1.0.0-81dfc2?style=flat-square&labelColor=19283e)](https://github.com/worldw1/StackSignal/releases/download/v1.0.0/StackSignal-1.0.0.jar) · [Source](https://github.com/worldw1/StackSignal/releases/download/v1.0.0/StackSignal-1.0.0-source.zip) |

<sub>Animated illustrations with example values. Select a preview to open the release.</sub>

### Combat and performance


| [ArmorGlance ↗](https://github.com/worldw1/ArmorGlance) | [CrystalTwirl ↗](https://github.com/worldw1/CrystalTwirl) | [PaceHUD ↗](https://github.com/worldw1/PaceHUD) |
| :--- | :--- | :--- |
| [![Animated armor durability warning](https://raw.githubusercontent.com/worldw1/worldw1/main/armor.gif)](https://github.com/worldw1/ArmorGlance) | [![A rotating crystal](https://raw.githubusercontent.com/worldw1/worldw1/main/crystal.gif)](https://github.com/worldw1/CrystalTwirl) | [![Animated FPS counter and sprint indicator](https://raw.githubusercontent.com/worldw1/worldw1/main/pace.gif)](https://github.com/worldw1/PaceHUD) |
| Track armor durability with color-coded warnings. | Adjust how fast end crystals spin while keeping gameplay unchanged. | Customize your FPS counter and see when sprint is active. |

<sub>Animated illustrations of ArmorGlance, CrystalTwirl and PaceHUD. Select a project to see its source and releases.</sub>

## Fabric 1.21.11 · Client collection

[All 18 JARs](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/worldw1-1.21.11-mods.zip) · [IntelliJ projects](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/worldw1-1.21.11-source.zip)

Click an illustrated preview for the mod download or release. Requires Java 21 and Fabric API. Gameplay testing pending.

### Crystal kit

| [CrystalStock](https://github.com/worldw1/CrystalStock) | [TotemCount · source](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/TotemCount-1.0.0-source.zip) | [PearlPulse · source](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/PearlPulse-1.0.0-source.zip) |
| :---: | :---: | :---: |
| [![CrystalStock](https://raw.githubusercontent.com/worldw1/CrystalStock/main/preview.gif)](https://github.com/worldw1/CrystalStock/releases/latest) | [![TotemCount](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/TotemCount.gif)](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/TotemCount-1.0.0.jar) | [![PearlPulse](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/PearlPulse.gif)](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/PearlPulse-1.0.0.jar) |

### Combat timers and gear

| [ShieldStatus · source](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/ShieldStatus-1.0.0-source.zip) | [CombatClock](https://github.com/worldw1/CombatClock) | [PotionFlow · source](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/PotionFlow-1.0.0-source.zip) |
| :---: | :---: | :---: |
| [![ShieldStatus](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/ShieldStatus.gif)](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/ShieldStatus-1.0.0.jar) | [![CombatClock](https://raw.githubusercontent.com/worldw1/CombatClock/main/preview.gif)](https://github.com/worldw1/CombatClock/releases/latest) | [![PotionFlow](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/PotionFlow.gif)](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/PotionFlow-1.0.0.jar) |

### Visual effects

| [HitTint · source](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/HitTint-1.0.0-source.zip) | [HandView · source](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/HandView-1.0.0-source.zip) | [PopEffects · source](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/PopEffects-1.0.0-source.zip) |
| :---: | :---: | :---: |
| [![HitTint](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/HitTint.gif)](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/HitTint-1.0.0.jar) | [![HandView](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/HandView.gif)](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/HandView-1.0.0.jar) | [![PopEffects](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/PopEffects.gif)](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/PopEffects-1.0.0.jar) |

### Input and connection

| [KeyPulse](https://github.com/worldw1/KeyPulse) | [BetterPing](https://github.com/worldw1/BetterPing) | [SmoothSwap · source](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/SmoothSwap-1.0.0-source.zip) |
| :---: | :---: | :---: |
| [![KeyPulse](https://raw.githubusercontent.com/worldw1/KeyPulse/main/preview.gif)](https://github.com/worldw1/KeyPulse/releases/latest) | [![BetterPing](https://raw.githubusercontent.com/worldw1/BetterPing/main/preview.gif)](https://github.com/worldw1/BetterPing/releases/latest) | [![SmoothSwap](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/SmoothSwap.gif)](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/SmoothSwap-1.0.0.jar) |

### Everyday tools

| [ChatClean](https://github.com/worldw1/ChatClean) | [ScreenshotPlus · source](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/ScreenshotPlus-1.0.0-source.zip) | [InventorySearch · source](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/InventorySearch-1.0.0-source.zip) |
| :---: | :---: | :---: |
| [![ChatClean](https://raw.githubusercontent.com/worldw1/ChatClean/main/preview.gif)](https://github.com/worldw1/ChatClean/releases/latest) | [![ScreenshotPlus](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/ScreenshotPlus.gif)](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/ScreenshotPlus-1.0.0.jar) | [![InventorySearch](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/InventorySearch.gif)](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/InventorySearch-1.0.0.jar) |

### Exploration

| [BiomeLens](https://github.com/worldw1/BiomeLens) | [ToolWarning · source](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/ToolWarning-1.0.0-source.zip) | [FullbrightToggle](https://github.com/worldw1/FullbrightToggle) |
| :---: | :---: | :---: |
| [![BiomeLens](https://raw.githubusercontent.com/worldw1/BiomeLens/main/preview.gif)](https://github.com/worldw1/BiomeLens/releases/latest) | [![ToolWarning](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/ToolWarning.gif)](https://raw.githubusercontent.com/worldw1/worldw1/main/mods-1.21.11/ToolWarning-1.0.0.jar) | [![FullbrightToggle](https://raw.githubusercontent.com/worldw1/FullbrightToggle/main/preview.gif)](https://github.com/worldw1/FullbrightToggle/releases/latest) |

## What I build

**Minecraft plugins** · Custom Java features for servers, from gameplay mechanics to moderation tools.  
**Websites** · Project pages and community sites that help visitors find information and get started.

![Java, Kotlin, HTML, CSS, JavaScript, MySQL, MongoDB, Redis, Git, Docker and Kubernetes](https://skillicons.dev/icons?i=java,kotlin,html,css,js,mysql,mongodb,redis,git,docker,kubernetes&theme=dark)

## GitHub activity

[View my GitHub contribution calendar ↗](https://github.com/worldw1?tab=overview#js-contribution-activity)  
<sub>Activity and streaks refresh hourly via <a href="https://github.com/worldw1/worldw1/actions/workflows/profile-stats.yml">GitHub Actions</a>. Days follow UTC. A streak stays active until a full day passes without a contribution.</sub>

[![GitHub followers](https://img.shields.io/github/followers/worldw1?style=flat-square&label=Followers&labelColor=19283e&color=95beff)](https://github.com/worldw1?tab=followers)
[![Stars across public repositories](https://img.shields.io/github/stars/worldw1?style=flat-square&label=Total%20stars&labelColor=19283e&color=81dfc2)](https://github.com/worldw1?tab=repositories&sort=stargazers)

<p align="center">
  <a href="https://github.com/worldw1?tab=overview"><img width="60%" align="middle" alt="GitHub contributions, current streak and longest streak" src="https://raw.githubusercontent.com/worldw1/worldw1/profile-charts/streak.svg" /></a>
  <a href="https://github.com/worldw1?tab=repositories"><img width="37%" align="middle" alt="Most used languages across public repositories" src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=worldw1&amp;layout=compact&amp;hide_border=true&amp;bg_color=101c30&amp;title_color=81dfc2&amp;text_color=b8cff5" /></a>
</p>

<sub>Language percentages reflect code size across public repositories. Private projects are excluded.</sub>

[![Recent GitHub contributions by worldw1](https://raw.githubusercontent.com/worldw1/worldw1/profile-charts/activity.svg)](https://github.com/worldw1?tab=overview)

### GitHub achievements

<a href="https://github.com/worldw1?achievement=pull-shark&amp;tab=achievements"><img height="68" align="middle" src="https://github.githubassets.com/assets/pull-shark-bronze-a37accb528d1.png" alt="Pull Shark" /> Pull Shark</a> &nbsp;&nbsp; <a href="https://github.com/worldw1?achievement=quickdraw&amp;tab=achievements"><img height="68" align="middle" src="https://github.githubassets.com/assets/quickdraw-default-39c6aec8ff89.png" alt="Quickdraw" /> Quickdraw</a>

## Work with me

Message me on Discord at **`assjfjcksnf`** with a short description of your project, who it’s for and your target date. For Minecraft projects, include your server software and game version.
