## Hi there 👋


<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=venom&height=250&color=0:020403,50:063D28,100:00FF88&text=BEKZODBEK&fontColor=FFFFFF&fontSize=65&fontAlignY=40&desc=JAVA%20BACKEND%20DEVELOPER&descSize=18&descAlignY=60&animation=fadeIn" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3000&pause=1000&color=00FF88&center=true&vCenter=true&width=650&lines=Hello%2C+World!+%F0%9F%91%8B;I'm+Bekzodbek+Mamadqodirov;Java+Backend+Developer+%E2%98%95;Spring+Boot+Enthusiast+%F0%9F%9A%80;Turning+Ideas+Into+Code+%E2%9C%A8" />

<br/>

<a href="https://github.com/MamadqodirovBekzodbek">
<img src="https://komarev.com/ghpvc/?username=MamadqodirovBekzodbek&style=for-the-badge&color=00FF88&label=PROFILE+VIEWS"/>
</a>

<a href="https://github.com/MamadqodirovBekzodbek?tab=followers">
<img src="https://img.shields.io/github/followers/MamadqodirovBekzodbek?style=for-the-badge&color=00FF88&labelColor=050505&logo=github"/>
</a>

</div>

---

## 👨‍💻 ABOUT ME

```java
public class Bekzodbek {

    private final String name = "Bekzodbek Mamadqodirov";
    private final String role = "Java Backend Developer";

    private final String[] languages = {
        "Java", "SQL"
    };

    private final String[] technologies = {
        "Spring Boot",
        "PostgreSQL",
        "Hibernate",
        "Git",
        "Maven"
    };

    private final String currentFocus =
        "Backend Development";

    private final String mindset =
        "Never Stop Learning 🚀";
}
```

- 🔭 Currently working on Java projects.
- 🌱 Learning Spring Boot and Backend Development.
- ☕ Interested in Java ecosystem.
- 🗄️ Working with PostgreSQL.
- 🎯 Building real-world projects.
- ⚡ Believe in consistency and continuous learning.

---

## ⚙️ TECH STACK

<div align="center">

### Languages
<img src="https://skillicons.dev/icons?i=java,postgresql&theme=dark"/>

### Frameworks & Tools
<img src="https://skillicons.dev/icons?i=spring,hibernate,maven,git,github,idea,postman&theme=dark"/>

</div>

---

## 📊 GITHUB STATISTICS

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=MamadqodirovBekzodbek&show_icons=true&hide_border=true&bg_color=050505&title_color=00FF88&icon_color=00FF88&text_color=FFFFFF"/>

<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=MamadqodirovBekzodbek&layout=compact&hide_border=true&bg_color=050505&title_color=00FF88&text_color=FFFFFF"/>

<br/><br/>

<img width="90%" src="https://streak-stats.demolab.com?user=MamadqodirovBekzodbek&theme=dark&hide_border=true&background=050505&ring=00FF88&fire=00FF88&currStreakLabel=00FF88"/>

</div>

---

## 📈 CONTRIBUTION ACTIVITY

<div align="center">

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=MamadqodirovBekzodbek&bg_color=050505&color=00FF88&line=00FF88&point=FFFFFF&area=true&hide_border=true"/>

</div>

---

## 🐍 CONTRIBUTION SNAKE

<div align="center">

<img src="https://raw.githubusercontent.com/MamadqodirovBekzodbek/MamadqodirovBekzodbek/output/github-contribution-grid-snake-dark.svg" width="100%"/>

</div>

---

## 🎯 CURRENT GOALS

- [x] Start learning Java
- [x] Explore Object-Oriented Programming
- [ ] Master Spring Boot
- [ ] Build professional REST APIs
- [ ] Develop advanced backend projects
- [ ] Become a professional backend developer

---

## 🤝 CONNECT WITH ME

<div align="center">

<a href="https://github.com/MamadqodirovBekzodbek">
<img src="https://img.shields.io/badge/GitHub-000000?style=for-the-badge&logo=github&logoColor=00FF88"/>
</a>

</div>

---

<div align="center">

### 💚 CODE. LEARN. BUILD. REPEAT.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00FF88,100:020403&height=120&section=footer"/>

<sub>Made with ☕ and passion for programming.</sub>

</div>


name: Generate Snake Animation

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest

    steps:
      - uses: Platane/snk@v3
        with:
          github_user_name: MamadqodirovBekzodbek
          outputs: |
            dist/github-contribution-grid-snake-dark.svg
      - uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

