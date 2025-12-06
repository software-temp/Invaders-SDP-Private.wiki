## 1. Introduction to temp Invader Game

###  1-1. What is Temp Invader Game?

Temp Invader Game is a modern reinterpretation of the classic Space Invaders.
It is a 2D arcade shooting game featuring seven progression-based stages (Level 1–7),
pattern-driven enemy AI, boss battles, and a skill & item system that adds strategic depth.

The game focuses on delivering:

          • Fast-paced bullet-hell combat

          • Stage-specific themes and atmosphere

          • Gradually increasing difficulty

          • An experience that aims for “more than just simple shooting.”

Temp Invader Game was developed not only as a gameplay project but also as a structured software system.
It adopts an MVC architecture, integrates pattern-based boss attack logic, and provides a modular setup for entities, items, and skills.


***


### 1-2. Why We Built It


✔ 1. Strengthening Team Development Experience

          • Applied a GitHub Flow branching strategy

          • Used a PR-centered code review workflow

          • Enabled automatic Jira ↔ GitHub integration for tracking issues and progress

          • Practiced Agile/SCRUM:
            Daily Scrum, Sprint Planning, Review, and Retrospective

✔ 2. Building a Well-Structured Codebase

          • Fully refactored legacy code into an MVC architecture

          • Clearly separated Model, View, Controller responsibilities

          • Improved maintainability with modular packages:
          Renderer, DTO, Entity, Pattern, etc.

✔ 3. Implementing Complex Game Systems

          • Designed multiple enemy movement & attack patterns

          • Built multi-phase boss battle patterns

          • Implemented a player skill system (Teleport, Invincibility, Charging, Origin Skill)

          • Developed a JSON-based level configuration system

✔ 4. Experiencing a Realistic Development Workflow

          • Worked in Sprint cycles for iterative development
          
          • Created a CI pipeline for automated build & test

          • Used GitHub Actions for continuous integration

          • Improved collaboration by handling large merge conflicts and cross-team communication

Through this project, our team gained hands-on experience not only in implementing game features,
but also in software design, collaboration, maintainability, scalability,
and structuring a full game system—skills aligned with real-world development practices.

### 1-3. Key Features

###  Player Skills

*  Teleport


https://github.com/user-attachments/assets/770f6945-e3a8-4e17-9382-655b0ebac663

Instantly moves the player to a short distance, allowing fast repositioning and emergency evasion.

*  Charging Skill

https://github.com/user-attachments/assets/b396539d-f391-4bca-89a0-d00ca0b693d8

A charged beam attack that covers a wide area.

*  Origin Skill

Attacks across the entire map while granting temporary invincibility during its activation.

###  Enemy Formation Patterns

*  Side Loop Formation

Enemies descend in a curved, half-circle path from both sides.
Once they leave the screen, they re-enter from the top and repeat the looping motion.

https://github.com/user-attachments/assets/33cec700-3b8a-42d6-9d62-a09d9dff5bf6


*  Cross Formation

Enemies move diagonally downward across the screen.
When they exit the screen, they return from the opposite diagonal side.

https://github.com/user-attachments/assets/f91a5edc-d6f7-4f94-9788-1ae6335c5eb5


*  Vertical Loop Formation

Enemies descend straight from the top to the bottom.
When they leave the bottom of the screen, they reappear at the top and loop continuously.

https://github.com/user-attachments/assets/5283d339-2fac-46d3-860c-9fda5f06d305

###  Boss Attack Patterns

*  Apocalypse Attack
*  Blackhole Pattern
*  Dash Attack
*  Spawn Mob Pattern
*  Time Gap Attack


### 1-4. Overall Gameplay Flow

* Temp Invader Game progresses through seven stages, each introducing new enemy patterns and attack behaviors.  
Players advance by defeating enemy formations using basic attacks and various skills.

* In the later stages, boss encounters appear with multi-phase attack patterns.  
Enemies drop items that help players adapt their playstyle throughout the run.

* As the game progresses, both difficulty and bullet density increase.  
The game ends when the player clears the final stage or loses all health, and all scores and coins are reset.


***

## 2. Game Story Overview (with GamePlay Demo video)
Level 1 - Contact


https://github.com/user-attachments/assets/44a0d2eb-3247-4bbc-8831-22361f11ba78


Level 2 — Ambush

https://github.com/user-attachments/assets/4964527f-b1ac-4c9e-af3e-e98cfbff052d


Level 3 — Nebula

[text](url)

Level 4 — The Fleet


Level 5 — Labyrinth


Level 6 — Swarm


Level 7 — Omega



