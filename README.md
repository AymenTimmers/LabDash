# Welcome to my LabDash project
The goal of this project is to build a dashboard for my homeserver. One of the reasons why i didnt just download and setup one of the many existing dashboard is because i needed a project to work on and because i wanted to try and make something that was more than just a simple dashboard.
Thats why i decided to add a plugin system so expanding the functionality is relatively easy and make it automatically detect all my docker containers.
My vision for the eventual final product is a dashboard that also acts as central control/management point for my server. If i have things like zombie processesses, vulnerbilaties etc. i want my dashboard to be able to instantly identify it.
I also want to have interaction with say my own cloud file system.
The endgoal is really to make this the "heart" of my technical setup.

<img width="2559" height="1265" alt="image" src="https://github.com/user-attachments/assets/89ba4053-471f-4972-82cb-75b81a092329" />

LabDash was made with the following technology:
C# dotnet,
SignalR,
DockerDotnet,
React,
TypeScript

Current version 1.0.0 features:
- System detection: Automatically detects OS, cpu usage, ram usage and disk drives.
- Docker detection: Automatically displays all containers on system, gets cpu and ram stats, gets detailed information like image and ports being used.
- Plugin system: Allows downloading of plugins based on DashPlugins contract to further expand functionality.

RoadMap:
- Customizable UI: Allow users to customize the look and layout of their dashboard.
- Security and Health: Aggregate server logs to collect potential vulnerbilaties or points of concern.
- Notification engine so you always stay up to date on whats happening with you server.
- Mobile app.
- A more robust and dynamic plugin system that will allow integration for plugins not specifically made for LabDash.


For more information on the plugin system: https://github.com/AymenTimmers/DashPlugins
