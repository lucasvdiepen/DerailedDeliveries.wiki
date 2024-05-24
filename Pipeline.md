## Roles
| Role          | Name   | Responsibilities                                                                                     |
| ------------- | ------ | ---------------------------------------------------------------------------------------------------- |
| Scrum master  | Amy    | Planning, keeping track of trello.                                                                   |
| Dev lead      | Lucas  | Setting up conventions, checking PRs on code quality and conventions.                                |
| Art lead      | Feline | Setting up the art style, checking/approving art. Checking PRs on the asset naming convention.       |
| Product owner | Joost  | Communication with the client, keeping track of the direction of the game.                           |
| Note-taker    | Piter  | Taking notes during meetings.                                                                        |

## Language

### English
* All folders, files, code, commits and documentation on GitHub.

### Dutch
* Presentations and other files stored on Teams.
* Discord.

## Code Convention

The Code Convention can be found [here](https://github.com/lucasvdiepen/DerailedDeliveries/wiki/Code-Conventions).

## Git Convention

The Git Convention can be found [here](https://github.com/lucasvdiepen/DerailedDeliveries/wiki/Git-Conventions).

## Software
An overview of all software used can be found [here](https://github.com/lucasvdiepen/DerailedDeliveries/wiki/Software).

## Third Party Assets
An overview of all third party assets can be found [here](https://github.com/lucasvdiepen/DerailedDeliveries/wiki/Third-Party-Assets).

## Communication
We use Discord for our internal communication and sharing WIP screenshots/gifs.

We use threads on Discord to discuss in subject categories. For example, a thread could be named `Win Screen`. In this thread we can send images and discuss this specific subject.

## Files
We store documents related to the project on Teams. Such as sprint review presentations and usertest video's.

Our the location of our files is [Teams > SDGA examen 2023 2024 > Channel Team 04 - Paladin > Files](https://mediacollegeamsterdam.sharepoint.com/:f:/r/teams/SDGAexamen20232024-Team04/Gedeelde%20documenten/Team%2004%20-%20Paladin?csf=1&web=1&e=tnCJvf).

## Trello
We use Trello for project management.

Our **Product backlog** can be found [here](https://trello.com/b/avpxSiSr/backlog).

Our **Sprint backlog** can be found [here](https://trello.com/b/cMZm0L7r/sprint-3).

List of agreements:
* Add your profile to the task you work on.
* Must comply with the DoD (Definition of Done) before a task or userstory is moved to done.
* Use story points and points consumed tags on user stories. We use [this](https://chromewebstore.google.com/detail/scrum-for-trello/jdbcdblgjdpmfninkoogcfpnkjmndgje) chrome extension.
* Userstories start with with `US 001.`. The number is unique for every userstory.
* Tasks start with the userstory number followed by the task number seperated with a dot, for example: `001.01 Write pipeline document`.

## Assets

All assets in the project should follow this [Asset Naming Convention](https://github.com/lucasvdiepen/DerailedDeliveries/wiki/Asset-Naming-Conventions).
And should be ordered according to this [Folder Structure](https://github.com/lucasvdiepen/DerailedDeliveries/wiki/Folder-Structure).

### Textures
For creating textures, sprites and UI we use [Photoshop](https://github.com/lucasvdiepen/DerailedDeliveries/wiki/Software).
* PNG file format.
* Maximum texture size is 1024px in width and 1024px in height.
* Minimum DPI is 72.

### Models
For creating models we use [Blender](https://github.com/lucasvdiepen/DerailedDeliveries/wiki/Software).
* Maximum polycount is 600 per model.
* Models are exported as FBX files.
* Use a control rig with inversed kinematics for animations where needed.

### 2D Animations
For creating 2D animations we use [Animate](https://github.com/lucasvdiepen/DerailedDeliveries/wiki/Software).
* Canvas size is 1024x1024 pixels.
* Framerate is 24 fps.
* Exported as sprite sequences.

### 3D Animations
For creating 3D animations we use [Blender](https://github.com/lucasvdiepen/DerailedDeliveries/wiki/Software).
* Use control rig (with inverse kinematics if necessary).
* Framerate is 24 fps.
* Exported as fbx then seperate the mesh and animation clips in Unity.

## Builds
If new big features are merged. We will build and test it with everyone on tuesday at 14:00.

## Technical Agreements
* Unity game view is set to `1920x1080`.
* Everyone works in their own Unity scene for every feature or fix.
* When a feature or fix is ready, it must be implemented in the development environment before it is merged.
* Generate unity meta files before you commit (use the unity inferface to import assets or keep unity open while importing assets).
* Unity canvas scalers are set to `Scale With Screen Size` and the reference resolution is set to `1920x1080`.
* Artists implement their own work in Unity and GitHub.
* In the project, all the folders and file names are in English.
* In the project, folders and file names don't have whitespaces, we use `UpperCamelCase` instead.

## Pull requests
* We work on seperate branches and make pull requests for every feature or fix.
* The dev lead checks on all conventions in general and on script logic before it is merged.
* The art lead checks if all art follows the styleguide before it is merged.
* The art lead checks if all assets follow the asset naming convention before it is merged.
* The feature or fix should be tested by the pull request author and someone else before it is merged.
* The latest version of the develop branch should be merged in the feature or fix branch before it is merged.