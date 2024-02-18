# Table of Contents
- [1. Introduction](#1-introduction)
    - [1.1. Purpose](#11-purpose)
    - [1.2. Scope](#12-scope)
    - [1.3. Product Overview](#13-product-overview)
        - [1.3.1. Product Perspective](#131-product-perspective)
        - [1.3.2. Product Functions](#132-product-functions)
        - [1.3.3. User Characteristics](#133-user-characteristics)
        - [1.3.4. Limitations](#134-limitations)
    - [1.4. Definitions](#14-definitions)
- [2. References](#2-references)
- [3. Specific Requeriments](#3-specific-requeriments)
    - [3.1. External Interfaces](#31-external-interfaces)
    - [3.2. Functions](#32-functions)
    - [3.3. Usability Requeriments](#33-usability-requeriments)
    - [3.4. Performance Requeriments](#34-performance-requeriments)
    - [3.5. Logical Database Requeriments](#35-logical-database-requeriments)
    - [3.6. Design Constraints](#36-design-constraints)
- [4. Video](#4-video)
- [5. Project Management](#5-project-management)
    - [5.1. Project (Backlog)](#51-project-backlog)
    - [5.2. Weekly Meetings](#52-weekly-meetings)
    - [5.3. Report Retrospective](#53-report-retrospective)
    - [5.4. Class Assignments](#54-class-assignments)

# 1. Introduction

## 1.1. Purpose
Dungeons and Dragons is a role-playing game in which several people come together and play as fictional characters in a world with a story of their own creation. The Dungeon Master is in charge of this task of creating and directing the players' campaign, a person who dedicates large amounts of time to thinking, designing and writing the history, culture, geography and other aspects of the world, and in addition to that, the course of story that the characters will follow. 

DnD AI is a solution so that the Dungeon Master's work does not become so exhausting and extensive, and so he and the other players can enjoy such role-playing games in a much more comfortable, simple and calm way. In addition to this, role-playing games depend entirely on the imagination of their players, so DnD AI serves as an assistant to make this imaginative process much easier, creating illustrations of the actions that players are taking, thus generating a better experience of the game. 

## 1.2. Scope
DnD AI is a game assistant service that will provide the players with a world that they can play in. This world will be written by an AI and will have its own history and culture and will be guiding the players through certain scenes, like the square of a game board, where they must act based on a few options. Every time a scene is over, depending on the players’ choices, the AI will write the next course of action and the history of the players will continue. 

Also, at every action that the players take, we will provide him with an AI-generated illustration of that action, providing this way a much better and visual experience. 

Our goal is to make DnD AI not just a game assistant but a platform that will serve as an online game board for role-playing games, in which players from all over the world can connect and experience easy, fun and exciting adventures. 

## 1.3. Product Overview

### 1.3.1. Product Perspective

### 1.3.2. Product Functions
- The user's first interaction with DnD AI will involve the initial creation of the world. 	Initially, the user will instruct the system to create a new game session and, consequently, generate a new world. The system will present the user with a summarized description of the world and offer the option to create a new one if they are dissatisfied. 

- Following this, users will receive three possible introductory stories of the world, each one with a goal that the player must archieve to finish the game. The player must select one of them. 

- Enabling them to create their characters in a fully customized manner. They will have the ability to customize their characters' physical appearance, race, stats, skills, and weapons. 

- As the story progresses to points where player action is required, users will be presented with a menu of actions from which they can select their desired course of action using natural language. 

- The actions taken by the players will dynamically influence the direction of the story. Consequently, each action taken will prompt corresponding modifications to the storyline. 

- Additionally, whenever players undertake a significant action, an illustration depicting the situation as accurately as possible will be provided. 

- During encounters with monsters, the damage inflicted or sustained by players will be accurately reflected. If a player's character dies, the game will conclude. 

- If the player fulfills the campaign (playable story) goal, the game is won and then concludes. 

### 1.3.3. User Characteristics
The target audience of DnD AI includes both experienced and inexperienced role-playing players. DnD AI serves as a solution not only for addressing the time constraints and burnout experienced by dungeon masters and players alike across various role-playing games but also for overcoming the barrier that prevents non-players from engaging due to assumptions about the games being overly complex and time-consuming. 

As such, users do not require any prior experience or knowledge to utilize DnD AI; all they need is a love for exploring uncharted worlds and a passion for immersing themselves in the campaign. 

### 1.3.4. Limitations

- Our project needs connection with the OpenAI API, which is the one that makes the initial story and develops the campaign route and understands the commands provided by the player in natural language. It’s indispensable, but it’s a paid API, so our balance could empty at anytime. 

- Also, DnD-AI must need connection with Dall-E API if we develop the AI Image Generation requirements for the character icon and epic scene images. At least that API is free. 

- For the course, we will deploy our project in google cloud, which has a 5 USD price per month. 

- All our requests (user-project and project-APIs) will be via HTTP. 

- An Internet connection is needed to use our project. 

- At least, all of the API requests must be faster than 10 seconds, so the player doesn’t get bored waiting for the story to develop, or his desired actions to be performed. 

- Our project is only usable from a computer, mobile devices sessions are not supported 

- The host’s computer should have a microphone entry to use the optional audio input, an alternative way to perform actions 

- The host’s computer must have a keyboard, to use the default terminal input. For our sake, that requirement is commonly fulfilled. 

- For the first functional deliverable, we will only support one simultaneous session of the game. We will see if the project could support more simultaneous sessions in the future. 

- For the first functional deliverable, we will only support one player per session. We will see if the project could support more players in the same session in the future. 

## 1.4. Definitions

- `AI (Artificial Intelligence):` Technology that enables machines to perform tasks that typically require human intelligence.
- `API (Application Programming Interface):` Set of rules allowing interaction between different software applications or components.
- `Authentication:` The process of verifying the identity of users or systems attempting to access the project, ensuring security.
- `Authorization:` Defines the permissions and access levels granted to authenticated users, contributing to a secure environment.
- `Campaign (DnD):` A series of connected adventures and narrative elements forming a larger story arc in Dungeons and Dragons.
- `Cloud Deploy:` The process of deploying and hosting applications or services on cloud infrastructure, providing scalability.
- `Console:` Gaming platform or electronic device designed to run video games.
- `Dall-E:` Artificial intelligence model developed by OpenAI to generate images based on textual descriptions.
- `Database:` A structured collection of data that the project utilizes for storing, retrieving, and managing information.
- `Django:` High-level web framework for Python that encourages rapid development and clean, pragmatic design.
- `Git:` Distributed version control system for tracking changes in source code during software development.
- `GitHub:` Web-based platform for version control and collaborative software development using Git.
- `HTTP (Hypertext Transfer Protocol):` Protocol for transmitting data over the internet.
- `Host:` A computer or system that provides services to other connected devices on a network.
- `Input:` Data or commands provided to a system, often through devices like keyboards, mouse, or other input interfaces.
- `Logging:` Recording events, actions, or errors within the project for debugging, monitoring, and analysis.
- `Middleware:` Acts as a bridge between different components of the project, facilitating communication and data exchange.
- `OpenAI:` Artificial intelligence research company that develops technologies such as GPT (Generative Pre-trained Transformer).
- `Python:` High-level programming language known for its readability and versatility.
- `Races (DnD):` Different fantasy species or groups of characters with unique traits and abilities in Dungeons and Dragons.
- `Role (DnD):` The character's function or purpose in a particular context, often referring to designated responsibilities or behavior in games or social situations.
- `Routing:` Defines how the project directs incoming requests to the appropriate endpoints or functions.
- `Session:` A period of interaction between a user and a system, often involving the exchange of information or data in a specific time frame.
- `Stats (Character and Monster Stats) (DnD):` Statistical data describing the abilities and characteristics of characters or monsters in role-playing games.

# 2. References

# 3. Specific Requeriments

## 3.1. External Interfaces

## 3.2. Functions
FR01. If the player wants to do certain actions, the dice roller must output an integer number between 1 and 20, so the action can or cannot be done, the action efectiveness also could be affected by the dice output. 

FR02. At the end of every non-battle turn the campaign generator must redact the next situation that happens in the campaign using AI,  writing the things that happens after the action is taken.  Also being coherent with the past situations, actions and initial story.

FR03.  The map visualizer shall show functional actions and dialogues  at the designated squares so the players can interact with them 

FR04. At the start of a game, the character creator shall help the player to create its character  bringing him the options to fully customize its appearence and to select his statistics (stats) according to a points system 

FR05.  The player interface could show an AI generated illustration of the character  after the player has chosen its appearence. 

FR06.  The player Interface must show the player's actual stats   

FR07. When the player executes an "epic scene", the interface shall show an AI generated image of that "epic" scene. An "epic" scene is when a player attacks a monster for the first time, or when he finds a chest.

FR08. When a turn ends, the interface's console must show the current situation in the campaign, enabling it to progress.  (It could be like "then, he was capable to open the door")  

FR09. In the start of a turn, the interface's console must show the avaliable recommended actions that the player can execute.  Besides they are recommended actions, the player can do almost anything they want (if his character and skills let him to do so), because thats the heart of the game, the creativity. 

FR10. In the start of a game, the interface's console should show at least three different initial histories to the player so he can choose in which world he wants to play.  The initial histories are AI generated, 

FR11. In the start of a game, the interface's console should receive the input from the player, choosing his initial story option.   

FR12. In the start of a turn, the input interpreter could receive the input as an audio from the player as an alternative form of controlling the character.  The system must understand what's the player saying and then do the actions requested.

FR13.  The map visualizer could show the player's and monster's icon,  so the player can locate himself and the monsters to understand the situation. 

FR14.  The input interpreter must understand the player's natural language  to transform it into actions that the program can excecute 

FR15.  The interface must be understandable and intuitive enough,  so any player can learn how to play without any difficulty 

FR16. After each action in a battle turn, the battle calculator must calculate the player's and monster's stats in a fight, according to the dice roll, attack and defense of the participants in the battle.

FR17. After the initial story is created, the map generator shall create a tile map to play in that session.   The map is generated automatically without any player intervention.

FR18. At the start of each turn, the input receiver could allow the user to move with the WASD keys. The player can move his character using WASD

FR19. At the end of every battle. the campaign generator must follow a coherent battle result based on the stats calculator's final calculus. Then enabling the player to continue with the campaign.

FR20. At the start of a game, the session system must enforce the user to start a session  so the game progress can be saved, and then the campaign should continue where it ended the last time. 

## 3.3. Usability Requeriments

UR01.  The session system must use the same play session that has been used previously everytime, until that campaign finishes 

UR02. At the start of a game, the campaign generator must create three possible initial stories. At least one of them must be logic enough to be usable in the campaign, so the player can select it. 

UR03. After the user selects the initial story, the map generator must create  a map  large enough to be played,  with at least 100 tiles.

UR04. After the user selects the initial story, the map generator must create  a map  with the items and monsters required to complete the campaign according to the selected initial story 

UR05. When the campaign goal has been fulfilled, the campaign generator must recognice that the player reached the end so the game can finish. The goal can be kill a specific monster, a number of monsters, found an item or reach a location.
 
UR06. In a battle, the battle calculator must recognice when a monster or a player is dead so the battle can finish and the player can continue doing actions in the campaign, or the game is finished if he dies. 

## 3.4. Performance Requeriments

PR01. In an important scene, the image generator shall  generate the illustration of that scene the most accurately possible  within 5 seconds

PR02. The system must function fast and without interrumptions regardless the amount of sessions being played at the same time 

PR03. After an user takes action, the system must query and send the information of the story of the actual campaign to the AI  so it knows how to continue the story coherently. 

PR04. When a player attacks a monster, the system  shall  reflect  the damage inflicted and sustained in the most efficient way possible so the data updates quickly, fluently and correctly. This way, the game experience can be logic and playable.

PR05. At the start of the campaign, if the player wants different options of story, the story generator shall  provide them new stories and worlds to choose within 10 seconds.

## 3.5. Logical Database Requeriments

DR01. After the initial story is created, the database must save that initial story,  so the campaign generator can develop the game story according to it. There are four versions: The long one presented to the user, the short one used in the prompts, the list of keywords also used in some prompts, and just the goal.

DR02. After the character is created and after each battle, the database must save the actual character's stats,  so the next battle can use them to do the calculus.

DR03. After the map is created and after each battle, the database must save the actual monsters' stats for each monster.

DR04. After each turn, the database shall save the actual monsters and character coordenades  so the map can use them to render.

DR05. After the character is created, the database shall save the character's own story and description  so the AI image generator can use that description to make his icon and epic scenes images. Character description is conformed by: race characteristics, role characteristics, abilities, age and clothes.

## 3.6. Design Constraints

# 4. Video

# 5. Project Management

## 5.1. Project (Backlog)
https://github.com/users/QuitoTactico/projects/1

## 5.2. Weekly Meetings
https://github.com/QuitoTactico/DnD-AI/wiki/Weekly-Meetings

## 5.3. Report Retrospective

- What should we continue to do (best practices)?

> Esteban: .

> Miguel: .

> Sebastián: .

- What should we start doing (process improvements)?

> Esteban: .

> Miguel: .

> Sebastián: .

- What should we stop doing (process problems and bottlenecks)?

> Esteban: .

> Miguel: .

> Sebastián: .


## 5.4. Class Assignments
https://github.com/QuitoTactico/DnD-AI/wiki/Class-Activities,-Diagrams-and-Models
