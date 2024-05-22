# 1. Project Requirements

[//]: # "List all functional requirements from Deliverable 1 and indicate which were developed and which were not. If new requirements were defined in the project's development, add them to this table as well. The requirements must be written in the correct format."

| Requirement ID | Requirement                                                                            | Developed?|
|------------------------|----------------------------------------------------------------------------------------|----------------------|
| FR01                   | If the player wants to do certain action, the dice roller must output an integer number between 1 and 20. | Yes                  |
| FR02                   | When executing important actions, the campaign generator must continue the story.       | Yes                  |
| FR03                   | The map should show interactive items.                                                  | Yes                  |
| FR04                   | Character creation interface.                                                          | Yes                  |
| FR05                   | Generate illustrations for the player's icons using AI.                                 | Yes                  |
| FR06                   | The player Interface must show the player's actual stats.                               | Yes                  |
| FR07                   | "Epic scenes" shown as AI generated images.                                             | Yes                  |
| FR08                   | Show the current situation in the campaign, enabling it to progress.                    | Yes                  |
| FR09                   | The interface's console must show the available recommended actions.                    | No                   |
| FR10                   | When creating a game, the system must generate at least three possible initial stories.  | Yes                  |
| FR11                   | To start a game, the player should be able to select between the three initial story options that were generated. | Yes                  |
| FR12                   | Receive the input as an audio to control the character.                                 | No                   |
| FR13                   | Map visualizer with players and monsters icons.                                         | Yes                  |
| FR14                   | Natural language interpreter and categorizer, to play using common writing.             | Yes                  |
| FR15                   | The interface must be intuitive enough to play without major difficulty.                | Yes                  |
| FR16                   | Battle calculator between player and monster, that uses dice roll.                      | Yes                  |
| FR17                   | Generate the campaign's map to play.                                                    | Yes                  |
| FR18                   | Moving the character with the WASD keys.                                                | Yes                  |
| FR19                   | The campaign generator must be coherent with the past events.                           | Yes                  |
| FR20                   | The game progress needs to be saved.                                                    | Yes                  |

FR09 and FR12 were not implemented because of this:

- `FR09`: Every implemented possible action is avaliable at anytime, this was unnecesary, and implementing it would be annoying to the players.
- `FR12`: There's no audio interpreter capable to recognize perfectly all the player voices using their hardware conditions. Trying this, will make the game recognicing desired actions so badly, that the players will want to quit by the frustration. With so many mistakes and things to lose... This will not be reachable, until a better model is published than ours.

# 2. Infographic

[//]: # "Make an Infographic of the Product/Service, which should contain the following parts: 1. Product Name 2. Authors + University 3. Problem it solves 4. Product description 5. Innovation, Differentiators, Product Benefits"

## 2.1. Product/Service Infographic

![DnD_AI_Infographic](https://github.com/QuitoTactico/DnD-AI/assets/99926526/97e60275-bb2d-4b44-b4d1-27430cd03770)

Yes, kinda informal, but this is very effective at attracting our main public

# 3. System Design

## 3.1. Deployment View

![image](https://github.com/QuitoTactico/DnD-AI/assets/99926526/86e26b31-1d0f-42b1-9711-fd7c978d79df)

> ### **UPDATES:**
> - There's no updates.

## 3.2. Implementation View

![Component Diagram 2 - DnD AI](https://github.com/QuitoTactico/DnD-AI/assets/99926526/41ecd0d0-a5cc-444f-b77d-b8d110da7528)

> ### **UPDATES:**
> - There's no updates.

## 3.3. Data Model

![image](https://github.com/QuitoTactico/DnD-AI/assets/99926526/d21830d8-146c-4c58-babd-e31f6f464096)

> ### **UPDATES:**
> - objectives_remaining added on Campaign
> - achievements added on Campaign
> - initial_context renamed to initial_story added on Campaign

# 4. Usability Analysis

## 4.1. Usability Analysis Table

| Comment / Observation | Possible Improvement Action | Improvement Implementation (Yes / No) |
|-----------------------|------------------------------|--------------------------------------|
| There are no fishes   | Adding fishes and water tiles | Not yet                              |
| The image generation is too slow | Using image generation in less actions | Yes             |
| The map loading is too slow | Map creation and rendering optimization | Yes |
| There are no optional bosses | Adding optional bosses | Yes |
| I can't use the same player in all the campaigns | Adding that option | Not yet |
|The game doesn't have all the things we have on our DnD sessions|Adding a way to customize and add characteristics for specific campaigns|No|
|The game can be difficult to understand for people new on this kind of games|Adding a guide|Yes|

# 5. Future Work

## 5.1. Future Functionalities

- The ability to talk with NPCs and another player's character
- Functional merchants
- Functional blacksmiths
- Doors that requires a key to be opened
- Sub-maps, like sub-structures. Like inns and dungeons
- Campaign connections with another campaigns, like a inter-dimensional portal
- Custom weapons
- Skills
- Specific skills, abilities, bonuses and/or statistics related to choosing a class or race
- Throwable objects
- Kill counter
- Complex and continuous campaign storytelling
- More structures to be generated
- Events
- Sub-missions or secondary objectives
- Key monsters to that objectives, like "kill this specific 4 goblins"
- Monsters and Bosses generation after the campaign is completed, "after-game" or "game +"
- Dynamic or adaptative difficulty
- Ability to share things from your inventory with the other players
- Inventory interface
- More items
- Item crafts
- Horses, cars, subways, speed upgrades, or a faster way to travel than the developed random portals
- Ability to use the same character on another campaign if you want to
- Account system, only you can use your character
- Voice recognition to play by just talking (faster and with better quality than our past tries)
- Effects or states for the weapons, to make more damage or inflict damage through several turns, like lightning powder or venom
- Potions to cure this effects or states 
- More damage types
- Adding Evade, Constitution, Recursiveness, Luck, Charisma and Wisdom to the statisics
- Player VS Player fights
- Post-game stats and achievements interface, to see the summary of the campaign and every player

But guess what, even with so much non-implemented functionalities, we developed a very complete and nice game experience, and this future functionalities are relatively easy to implement with the things we have already, that's great!, isn't?

# 6. Repository

## 6.1. Repository Link

https://github.com/QuitoTactico/DnD-AI/

### 6.1.1. README

#### 6.1.1.1 Libraries Required:

This libraries are also written in requirements.txt
```
django
pillow
django-extensions
pydotplus
faker
bokeh
openai
langchain
langchain_openai
google-generativeai
numpy
python-dotenv
requests
```

Use this to install the libraries, execute it on the root folder of the project
```
pip install -r "requirements.txt"
```

#### 6.1.1.2 Commands to Run the Program:

```
python manage.py runserver   # on windows
python3 manage.py runserver  # on linux
```

#### 6.1.1.3 AI usage requirements

- For image generation is needed either a `OpenAI API key` or a `HuggingFace API key`.  
- For action interpretation, storytelling and campaign's info providing, a `Google Gemini API key` is needed. OpenAI GPT option will be re-added in the future.

You can provide this keys either creating a file called `api_keys.env` on the root dir of the project.

```
# api_keys.env
# on root dir of the project

openai_api_key = 
hf_api_key = 
gemini_api_key = 
```

Or a file called `API.py` on `/DnD_AI/` (the application, not the project). At the same level of `functions_AI.py`, the file that uses the api keys.
```
# API.py
# on same folder as /DnD_AI/functions_AI.py

openai_api_key = " "
hf_api_key = " "
gemini_api_key = " "
```

In any case, `the game is still playable with some (or none) of the API keys`. While AI generated images being replaced with placeholder images and action inputs not being interpreted, but supporting the use of commands instead.


# 7. Video

[//]: # "Add the link to the video, ensuring access (YouTube, Vimeo). All members must appear at some point in the video. Length of the video: Between 00:04:00 and 00:05:00 minutes. Video structure: 1. Pitch, presented by ONE of the members [00:01:00 minutes]. Team members Project name Problem Solution Evidence of the application's operation, highlighting the most important functionalities [00:03:00 minutes]. Evidence of the Product Owner's and/or potential users' perceptions [00:01:00 minutes]."

## 7.1. Video Link

Pitch, problem and solution, review 1
https://www.youtube.com/watch?v=wstDAuMiXww

Review 2
https://www.youtube.com/watch?v=GX2EiZJsDOU

[![alt text](https://raw.githubusercontent.com/QuitoTactico/DnD-AI/main/static/DnD_right.png)](https://www.youtube.com/watch?v=wstDAuMiXww)

# 8. Project Management

## 8.1. Backlog

https://github.com/users/QuitoTactico/projects/1/views/1

## 8.2. Weekly Meetings

https://github.com/QuitoTactico/DnD-AI/wiki/Weekly-Meetings

## 8.3. Retrospective

- What should we continue to do (best practices)?

> Esteban: Making the things funny always help, just feel free to add anything you want to the project and you will work almost endlessly, because now it's not just a project, is a hobby, you are not even working, you are having fun!. It becomes something more similar to a personal project than an academic one, so you will want to continue developing in your free time, because it makes you feel better!. I appreciate much more the creativity freedom than before.

> Miguel: Continue doing more js in the front so the app can be faster and more interactive.

> Sebastián: Having a lot of passion for the project and making feedback between ourselves.

- What should we start doing (process improvements)?

> Esteban: I know i need to be rigid with the things i require from others. I am not asking, I just NEED that to continue. But i could ask it in a better way, a more friendly one, that makes the person think that it's not "work", or something they don't want to do. My excessive asking for "©The Front™" made the things boring or repulsive. Also, obviously I need to take care of myself, I never thought I would leave out something as important as sleep. Not even "sleep well", sleep IN GENERAL, I am not sleeping right now!, but that's because I physically can't until I have done everything I have to do, this delivery for example. I never wanted to be the "uuh, how's going?, do you finished the thing I asked to you?, do you need help?" that asks the same thing endlessly and it's so intense, but maybe that's necessary at some point. I hope to transmit my passion with all my future teammates to make them work more, and faster, like as I said about thinking on it as a personal project, that will also upgrade their work conditions, because they are developing something they want to, and not "something Esteban told them to do". When the people doesn't fulfill my expectations about the time they need to do something, I say "jesus christ, I will do it myself then", BUT MY EXPECTATIONS ARE SO HIGH, they sleep!, they have lifes and self-care, they have their own projects they have to do (but me too...), so I can't expect that almost-obsessive work from everybody, I just can't do everything because of their "slowness", it's just my trust in them... They are just normal, I am the fucking freak, JUST LOOK AT ME RIGHT NOW, I SHOULD BE SLEEPING LIKE EVERYBODY ELSE. What am I doing...

> Miguel: i want to improve many functionalities in the front so we can have asynchronous code to call the APIs, make the map from scratch so it can be calculated in the front and not in the back, giving the game a more appealing look, make a dice roll when you are playing, calculate more thing in the front with js like damage and other things.

> Sebastián: Having a better distribution of the workload and requirements. (I feel a little bad because Esteban made a lot)

- What should we stop doing (process problems and bottlenecks)?

> Esteban: Get my team used to needing to be told what to do. That created so much bottlenecks, and getting up to date at the project became difficult for them. I just made so much things without showing them to my team, I told them, but I didn't show it. This could make it difficult to understand the current status and needs of the project. All this "game thing" was my idea, I wanted something to share with my childhood friends, I fell sorry for put my teammates in this situation, making them to help me with my personal goals and not thinking on the things they really wanted to do. There's so much things i need to upgrade in myself and in my behavior with my next teammates, I just hope to not be in this conditions again in my life.

> Miguel: Not spending enough time, but that depends on the other subjects, so I think in vacations we will invest more time.

> Sebastián: I think we have made everything great, the only thing I say we should improve is making the weekly reunions more organized.

# 9. Sprint Review

## 9.1. Sprint Review

1. **Pitch:** Performed by Sebastián or Miguel
2. **Demo of Functionality:** Performed by Esteban
