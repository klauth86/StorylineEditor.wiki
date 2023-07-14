# Welcome to Storyline Editor wiki
Here you can find all basic information about functionality and go through all steps to use it for your own project:
- Introduction
- Settings
- Overview

Feel free to contact us:
* Support via Discord - https://discord.gg/akPhcCHE
* Donate to project - paypal.me/ArturKhairullin

## Introduction
**Storyline Editor** is a very simple and lightweight app for narrative designers to develop video game story in terms of locations, characters, items (inventory - for characters to have), actors (not inventory - houses, monuments, etc in locations), quests, dialogs and replicas.

![Screenshot01](https://github.com/klauth86/StorylineEditor/assets/19683396/ca40dad9-815c-4a97-bee9-52d2f008582c)

## Settings
![Screenshot02_Settings](https://github.com/klauth86/StorylineEditor/assets/19683396/63daa5fd-d3f3-4d62-9a15-d65462838e5b)

1) **Open** - with this command you can open project from existing data file
2) **Save** - with this command you can save project to data file. If you have not saved it before, you will be asked what file it should be saved to. In case if you have saved it before, project will be saved in its current file
3) **Settings** - with this command you can set up localization (at the moment there are only three languages - ENG, RUS, UKR)

## Tabs overview

Basic commands for all tabs are same:

![Screenshot01_BasicCommands](https://github.com/klauth86/StorylineEditor/assets/19683396/aa3f6b5a-a523-4270-970b-2bf7107e5f03)

1) **Create** - with this command you can create element item for this Tab. For example, if you are working in Characters tab - character item will be created, if you are working in Replicas tab - replica item will be created, etc...
2) **Create folder** - with this command you can create folder item. This helps to keep all items in organised way (similar to most moder OS)...
3) **Remove** - with this command you can remove selected item. If it is folder item, it will be removed with all content under it (similar to most moder OS)...
4) **Cut** - used in pair with **Paste** command, with this command you can cut selected item for pasting it somewhere else
5) **Paste** - used in pair with **Cut** command, with this command you can paste previously cut item in destination place

Basic commands for Rich Text:

![Screenshot02_RichText](https://github.com/klauth86/StorylineEditor/assets/19683396/cd3628f4-3d17-4332-8ce2-6ed9eafe6f87)

Bold, Italic and Underlined styles are only declarative in Storyline Editor app itself, but after importing to Unreal Engine they are represented as Rich Text Box Styles and can be used to customize different parts of paragraphs to give more attention to some parts, or just highlight character names, emotional intense, etc...

Some common things:

- Items are sorted with alphabetical order, firstly goes all folders, then all elements

- You can jump in folder item by **Mouse Left Button** double click and jump out to any upper hierarchy level with click on Path line ![Screenshot01_Path](https://github.com/klauth86/StorylineEditor/assets/19683396/f08f7a8f-dac2-401e-9765-606ad98145b1)

- You can drag and drop items to visible folders by **Mouse Left Button**

Overview:

- **Locations** - in this tab you can create locations for your story. At the moment locations are not fully participating in story logic flow and should be considered more as metadata...
- **Characters** - in this tab you can create characters for your story. Characters can be used when working with Dialogs, Replicas, Game events, Predicates to build story logic flow...
- **Items** - in this tab you can create items (inventory - for characters to have) for your story. Items can be used when working with Dialogs, Replicas via Game events and Predicates to build story logic flow...
- **Actors** - in this tab you can create actors (inventory - for characters to have) for your story. Items can be used when working with Dialogs, Replicas via Game events and Predicates to build story logic flow...
- **Journal** - in this tab you can create quests for your story. Quests are represented as graphs with nodes. They can be used when working with Dialogs, Replicas via Game events and Predicates to build story logic flow...
- **Dialogs** - in this tab you can create dialogs for your story. Dialogs are represented as graphs with nodes. They can be used when working with other Dialogs, Replicas via Game events and Predicates to build story logic flow...
- **Replicas** - in this tab you can create replicas for your story. Replicas are represented as graphs with nodes. They can be used when working with Dialogs, other Replicas via Game events and Predicates to build story logic flow...

