# LINUX EXPLODE — the wiki

**LINUX EXPLODE** shows what's going on inside your computer: temperatures, fans, consumption, disks, network, and the real speed of your processor and graphics card. It's a Linux application with its own window, and it doesn't need root for almost anything.

This wiki explains **how to install** and **what each page is for**, without assuming you already know what a "hwmon" or "S.M.A.R.T." is. If a term appears and isn't explained, look it up in the [Glossary](Glossario).

---

## Start here

1. **[Install](Instalar)** — what you need, how to install via Flatpak and how to update.
2. **[First steps](Primeiros-passos)** — the window, theme, scale, languages and keyboard shortcuts.
3. Choose the page that answers your question in the table below.

## Which page answers my question?

| I want to know… | Go to |
|---|---|
| What computer is this? What CPU, how much RAM, what graphics card? | [Sistema](Pagina-Sistema) |
| Is it hot? Are the fans working? How much does it consume? | [Sensores](Pagina-Sensores) |
| Is the disk good? How many hours does it have? | [Discos](Pagina-Discos) |
| How fast is my PC? And the graphics card? | [Benchmark](Pagina-Benchmark) |
| Can it handle load? Does it overheat? Is it stable? | [Stress](Pagina-Stress) |
| Is the internet good? What latency do I have? | [Rede](Pagina-Rede) |
| Is the motherboard using the full slot? What's connected via USB? | [Dispositivos](Pagina-Dispositivos) |
| I want a report to save or share | [Relatório](Pagina-Relatorio) |
| I prefer working in the terminal | [Linha de comandos](Linha-de-comandos) |
| Something doesn't appear or doesn't work | [Problemas comuns](Problemas-comuns) |

## Summary in three lines

- It reads hardware **directly from the kernel** (`/sys`, `/proc`, DMI) — no extra programs and no root.
- It has **eight pages** and a command line with the same data.
- It is available in **Portuguese, Spanish and English**, and opens in Portuguese.

![System page](https://raw.githubusercontent.com/nbtech-prox/LinuxExplode/main/docs/wiki/pagina-sistema.png)

> **In plain language:** it's like a car dashboard. Instead of lights and pointers, it shows numbers — and always says where each number comes from. When the machine doesn't have that sensor, it writes "no sensor" instead of inventing a value.
