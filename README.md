<!-- SECOURSES:START -->
<div align="center">

# Client-Server Game in C#: Stop Cheating and Hacking in .NET 6

**Build a small online RPG in C# where the server owns every rule: WPF client, ASP.NET Core web API and SQL Server, explained in a free 4-hour video.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/videos/stop-cheaters-in-your-online-game-keep-the-data-on-the-server-never/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=MFk6x-r6HEw"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **Course materials by Dr. Furkan Gözükara.** The lectures are free to watch. More files, apps and direct support are on Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Questions about using the materials? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).

Everything inside a client program can be read or changed by its user. This project by Dr. Furkan Gözükara shows the safe way to build an online game or any other networked application: the client sends actions, the server checks them and keeps the data.

The result is a playable mini RPG. A user registers, logs in and hunts monsters, while all fights and levels are worked out on the server.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=MFk6x-r6HEw"><img src="https://img.youtube.com/vi/MFk6x-r6HEw/maxresdefault.jpg" width="100%" alt="Stop Cheaters in Your Online Game: Keep the Data on the Server, Never in the Client (C#, .NET 6)"></a><br><a href="https://www.youtube.com/watch?v=MFk6x-r6HEw"><b>Stop Cheaters in Your Online Game: Keep the Data on the Server, Never in the Client (C#, .NET 6)</b></a><br><a href="https://furkangozukara.com/videos/stop-cheaters-in-your-online-game-keep-the-data-on-the-server-never/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=jRTA0iLjv6M"><img src="https://img.youtube.com/vi/jRTA0iLjv6M/maxresdefault.jpg" width="100%" alt="Instant Pathfinding, No Runtime Calculation: Precompute Every Tile of a Real 2D MMORPG in C#"></a><br><a href="https://www.youtube.com/watch?v=jRTA0iLjv6M"><b>Instant Pathfinding, No Runtime Calculation: Precompute Every Tile of a Real 2D MMORPG in C#</b></a><br><a href="https://furkangozukara.com/videos/instant-pathfinding-no-runtime-calculation-precompute-every-tile-of-a/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 🔐 How the cheating is stopped

| Danger | Answer in this project |
|---|---|
| A password inside the client can be read with a decompiler | The client has no database access. It only sends HTTP requests |
| A player changes health, level or experience in memory | Fights, experience and levels are calculated on the server |
| Somebody sends requests in the name of another player | Every call after login carries a random 64-character code that the server checks |
| SQL injection through the login form | All queries use parameters |
| Stolen user table | Passwords are stored as hashes |

## 🗂️ Source code

**Client, a WPF desktop app:** [Client Server Project](Client%20Server%20Project)

- [MainWindow.xaml.cs](Client%20Server%20Project/MainWindow.xaml.cs): register, login and play tabs
- [database table query.sql](Client%20Server%20Project/database%20table%20query.sql) and [game.bak](Client%20Server%20Project/game.bak): the database as a script and as a backup

**Server, an ASP.NET Core MVC web API:** [Server Side Application](Server%20Side%20Application)

- [RemoteOperationsController.cs](Server%20Side%20Application/Controllers/RemoteOperationsController.cs): `DoRegister`, `DoLogin`, `RefreshUserCharacter` and `HuntMonster`
- [DbConnection.cs](Server%20Side%20Application/DbConnection.cs): parameterized SQL commands
- [Models](Server%20Side%20Application/Models): the data that travels as JSON

## ▶️ Run it on your PC

1. Create the database in SQL Server with the script or restore the backup.
2. Open the server solution, check the connection string in `DbConnection.cs` and start it.
3. Open the client solution, set the server address (`srGlobalUrl` in `Extensions.cs`) and start it.
4. Register a user, log in and hunt a monster.

## 🎬 Parts of the 4-hour video

- 0:07:05 Reading a password out of a published client
- 0:16:37 Server project and database tables
- 0:27:53 Building the web API
- 1:15:30 Login codes and game logic
- 3:30:49 Hosting on Windows Server with IIS

Open the [video on YouTube](https://www.youtube.com/watch?v=MFk6x-r6HEw) or the [page with all chapters](https://furkangozukara.com/videos/stop-cheaters-in-your-online-game-keep-the-data-on-the-server-never/).

## 🎮 From the same game world

[Pathfinding for 2D tile maps](https://github.com/FurkanGozukara/pathfinding-2d-tile-map) calculates every route of the browser game MonsterMMORPG in advance. More from SECourses: [all apps and tutorials](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses)

## 📖 Guides on furkangozukara.com

- [C# .NET Based Business Applications Coding Videos](https://furkangozukara.com/playlists/c-net-based-business-applications-coding-videos/): Real-world C# .NET coding videos: build business and utility applications, batch image converters, multiplayer game servers.
- [ASP.NET Core MVC Full Course - C# And BootStrap Version 5 - Responsive Web Programming With Tutorials 👨‍💻 (FREE)](https://furkangozukara.com/playlists/asp-net-core-mvc-full-course-c-and-bootstrap-version-5-responsive-web/): A free ASP.NET Core MVC course: build a responsive website with C# and Bootstrap 5.
- [Cyber Security Full Course for Beginners - Security of Information Systems 👨‍💻 (FREE)](https://furkangozukara.com/playlists/cyber-security-full-course-for-beginners-security-of-information/): A free cyber security course for beginners on the security of information systems: information security concepts, security management and governance.
- [C# Programming (Advanced/Intermediate) Full Course 👨‍💻 (FREE)](https://furkangozukara.com/playlists/c-programming-advanced-intermediate-full-course-free/): A Comprehensive Guide to .NET Programming, Database Design.

## ❓ Questions and answers

**How do I prevent cheating in an online game?**

Never trust the client. Let it send only the player's actions, and calculate and store every result on the server.

**Can code obfuscation protect a password in my app?**

No. Whatever the client contains can be extracted in the end. Keep connection strings and secrets on the server.

**Which technologies does the project use?**

C# with .NET 6, WPF for the client, ASP.NET Core MVC for the web API, JSON over HTTP and Microsoft SQL Server.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

<!-- SECOURSES:END -->
