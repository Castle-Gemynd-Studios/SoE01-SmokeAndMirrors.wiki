# Agile in Action

_Posted: 09 Jan 2021, 2:42 PM_  
_By: Gabriel Hanna_

[Back to DevBlog](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki/DevBlog-_-Home)

[Back to Home](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki)

***

Time to get our project set up and ready to work with! We'll follow an [Agile methodology](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki/DevBlog-_-Dev-Intro#the-method-agile) as we get the app set up.

Before we start, we need a good idea of what kind of app we are building.

## Project Scope and the First Sprint

Every carefully-planned project needs a clearly-defined scope. We can think of scope as a mission statement for an app. It defines what we _want_ and _don't want_ the app to be. Including both gives the development team (or developer for one-man projects) direction during development and sets up guard rails against feature creep.

Here's a summarized scope statement for this project defined as features for a text-adventure RPG. We'll use some expectations of this hybrid genre as well as from the basic project summary on the [home page](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki#project-overview):

> **Include** in this game:
> - **Basic Interactions** (moving between rooms, looking around in a room, collecting items, dropping items, examining items, using/equipping items)
> - **Combat** (using/switching weapons, targeting enemies, taking damage, dodging/blocking, armor)
> - **Magic** (learning spells, casting spells, spell cost)
>   - _Spells will be grouped into schools with a small number of effects._
> - **Stealth** (stealth mode, enemy awareness)
> - **Story Interactions** (NPCs, speaking with NPCs, narrative segments, main quests, abandoning quests)
> - **Crafting** (spells, spell effects, smith NPC)
> - **Exploration** (explore the mainland of a small continent, small population)
> - **Power System** (power stat, power quests, enemy groups gain power)
>
> **Don't include** in this game:
> - **Story Interations** (more than one active quest)
> - **Crafting** (raw materials, smithing skill)
> - **Exploration** (don't explore the entire continent, randomly generated NPCs)

This document will be referenced frequently during the sprint.

### Prototypes: Visual Concepts

Another helpful asset is an interactive prototype. They say a picture is a thousand words, and this is especially true with prototypes. This can be as simple as a series of concept sketches or wireframes.

Alternatively, there are a few online prototyping tools out there. Feel free to look at the basic [Figma](figma.com) prototype for [this project](https://www.figma.com/proto/Axa80lGXp1Spg55fwm4jcY/SoE01-Smoke-and-Mirrors?node-id=373%3A1&viewport=585%2C-63%2C0.5908284783363342&scaling=scale-down).

### Scoping Down

As this game is an RPG, our scope statement looks ambitious, even more so in one sprint. So, we'll have to scale our initial concept down to the most important features.

First and foremost, this game must be an interactive text-adventure (buttons, not typing). So, we'll include all of the basic interaction features in the scope of the sprint.

### Adding Cards to a [Kanban Board](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki/DevBlog-_-Dev-Intro#the-roadmap-kanban-boards)

Using the items from the basic interactions list in the scope statement, we can make cards to place on a Kanban board.

> **Basic Interactions** (moving between rooms, looking around in a room, collecting items, dropping items, examining items, using/equipping items)

Each card represents a simple task. However, the interactions above imply that there are some underlying tasks that we didn't put include in the scope statement. For example, "moving between rooms" implies that the game must have rooms and that the player can occupy a room. We will also need some kind of player object or avatar. So, "moving between rooms" can be broken into 4 tasks (player avatar, the avatar can occupy a room, rooms, and avatar can move between rooms). The rooms must also connect. (Another card!)

These cards will be placed in a "Project Backlog" column on a Kanban board.

### Sprint Boards

Each sprint will have its own tasks to manage. One way to organize the workload is to use several Kanban boards when working on the project, one for documentation and one for each sprint. When one sprint is complete, the cards from the backlog can be moved to the next sprint board.

***

[Next: Selecting Frameworks](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki/DevBlog_002-Selecting-Frameworks)  
[Back: Intro](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki/DevBlog-_-Dev-Intro)

***

[Back to DevBlog](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki/DevBlog-_-Home)

[Back to Home](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki)
