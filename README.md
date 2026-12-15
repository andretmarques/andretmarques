<picture>
  <source media="(prefers-color-scheme:dark) and (prefers-reduced-motion: no-preference)" srcset="lisbon-waterfront-dark-wave.webp">
  <source media="(prefers-color-scheme:dark)" srcset="lisbon-waterfront-dark-still.webp">
  <source media="(prefers-reduced-motion: no-preference)" srcset="lisbon-waterfront-wave.webp">
  <img src="lisbon-waterfront-still.webp" alt="Pixel art of Lisbon with Opus and Astra waving beside the Tagus.">
</picture>

# André Marques

I build things. Software things.

**Mobile software engineer building global streaming platforms.**

## [Pixel Agent Pals](https://github.com/andretmarques/pixel-agent-pals)

I use Claude Code and Codex in parallel. I built Pals to see when either needs a decision and find the pull requests they open.

### AI workbench

<details name="ai-workbench">
<summary>Open a Pals front-desk call</summary>

<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/andretmarques/pixel-agent-pals/main/docs/mixed-room.gif">
  <img src="https://raw.githubusercontent.com/andretmarques/pixel-agent-pals/main/docs/mixed-room.png" width="640" alt="Sol leaves its desk in the recipe-box project to ask whether to run the recipe conversion tests.">
</picture>

Sol walks to the front desk when Codex has a question. The studio reads the waiting state from local session records. Once the developer answers in Codex, Sol returns to its desk.

</details>

<details name="ai-workbench">
<summary>Trace a Codex pull request</summary>

Pals reads the exit code and GitHub URL from the same completed command. A successful result becomes a link on the desk that opened it.

```mermaid
flowchart LR
    accTitle: How a Codex pull request reaches its desk
    A["Completed Codex command"] --> B["Successful exit + PR URL"]
    B --> C["Link on the agent’s desk"]
```

The first version missed commands wrapped in a shell. The tests now cover those commands and check that links stay with the right desk. Browser checks cover Chromium, Firefox, and WebKit at phone, tablet, and desktop sizes.

[Read the merged change](https://github.com/andretmarques/pixel-agent-pals/pull/347)

</details>

<details name="ai-workbench">
<summary>Spin the studio in 3D</summary>

Drag to rotate. Two agent desks share one front desk. The model is built from voxel parts.

```stl
solid agent_studio
facet normal -1 0 0
outer loop
vertex 0 0 1
vertex 0 1 1
vertex 0.0 11.5 0.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0 1 1
vertex 0 23 1
vertex 0.0 11.5 0.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0 23 1
vertex 0 23 0
vertex 0.0 11.5 0.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0 23 0
vertex 0 0 0
vertex 0.0 11.5 0.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 0 0 0
vertex 0 0 1
vertex 0.0 11.5 0.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 1 2
vertex 1 3 2
vertex 1.0 11.5 1.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 3 2
vertex 1 12 2
vertex 1.0 11.5 1.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 12 2
vertex 1 14 2
vertex 1.0 11.5 1.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 14 2
vertex 1 21 2
vertex 1.0 11.5 1.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 21 2
vertex 1 22 2
vertex 1.0 11.5 1.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 22 2
vertex 1 22 1
vertex 1.0 11.5 1.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 22 1
vertex 1 1 1
vertex 1.0 11.5 1.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 1 1
vertex 1 1 2
vertex 1.0 11.5 1.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 14 3
vertex 1 21 3
vertex 1 21 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 1 14 3
vertex 1 21 2
vertex 1 14 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3 11 6
vertex 3 12 6
vertex 3.0 13.0 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3 12 6
vertex 3 14 6
vertex 3.0 13.0 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3 14 6
vertex 3 15 6
vertex 3.0 13.0 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3 15 6
vertex 3 15 5
vertex 3.0 13.0 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3 15 5
vertex 3 14 5
vertex 3.0 13.0 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3 14 5
vertex 3 12 5
vertex 3.0 13.0 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3 12 5
vertex 3 11 5
vertex 3.0 13.0 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3 11 5
vertex 3 11 6
vertex 3.0 13.0 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3 12 5
vertex 3 14 5
vertex 3 14 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3 12 5
vertex 3 14 2
vertex 3 12 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3 17 5
vertex 3 18 5
vertex 3 18 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 3 17 5
vertex 3 18 3
vertex 3 17 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 12 11
vertex 4 13 11
vertex 4 13 8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 12 11
vertex 4 13 8
vertex 4 12 8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 16 3
vertex 4 17 3
vertex 4.0 17.5 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 17 3
vertex 4 18 3
vertex 4.0 17.5 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 18 3
vertex 4 19 3
vertex 4.0 17.5 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 19 3
vertex 4 19 2
vertex 4.0 17.5 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 19 2
vertex 4 16 2
vertex 4.0 17.5 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 16 2
vertex 4 16 3
vertex 4.0 17.5 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 16 9
vertex 4 17 9
vertex 4.0 16.5 6.0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 17 9
vertex 4 17 5
vertex 4.0 16.5 6.0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 17 5
vertex 4 17 3
vertex 4.0 16.5 6.0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 17 3
vertex 4 16 3
vertex 4.0 16.5 6.0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 16 3
vertex 4 16 9
vertex 4.0 16.5 6.0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 17 9
vertex 4 19 9
vertex 4.0 18.0 7.0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 19 9
vertex 4 19 5
vertex 4.0 18.0 7.0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 19 5
vertex 4 18 5
vertex 4.0 18.0 7.0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 18 5
vertex 4 17 5
vertex 4.0 18.0 7.0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 17 5
vertex 4 17 9
vertex 4.0 18.0 7.0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 18 5
vertex 4 19 5
vertex 4 19 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4 18 5
vertex 4 19 3
vertex 4 18 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5 14 7
vertex 5 15 7
vertex 5.0 15.0 6.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5 15 7
vertex 5 16 7
vertex 5.0 15.0 6.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5 16 7
vertex 5 16 6
vertex 5.0 15.0 6.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5 16 6
vertex 5 15 6
vertex 5.0 15.0 6.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5 15 6
vertex 5 14 6
vertex 5.0 15.0 6.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 5 14 6
vertex 5 14 7
vertex 5.0 15.0 6.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6 12 8
vertex 6 13 8
vertex 6 13 6
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6 12 8
vertex 6 13 6
vertex 6 12 6
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6 16 9
vertex 6 19 9
vertex 6 19 8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6 16 9
vertex 6 19 8
vertex 6 16 8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 7 15 7
vertex 7 16 7
vertex 7 16 6
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 7 15 7
vertex 7 16 6
vertex 7 15 6
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 8 16 9
vertex 8 19 9
vertex 8 19 8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 8 16 9
vertex 8 19 8
vertex 8 16 8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 10 3 6
vertex 10 4 6
vertex 10.0 4.5 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 10 4 6
vertex 10 6 6
vertex 10.0 4.5 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 10 6 6
vertex 10 6 5
vertex 10.0 4.5 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 10 6 5
vertex 10 3 5
vertex 10.0 4.5 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 10 3 5
vertex 10 3 6
vertex 10.0 4.5 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 10 12 5
vertex 10 14 5
vertex 10 14 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 10 12 5
vertex 10 14 2
vertex 10 12 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11 2 4
vertex 11 3 4
vertex 11.0 4.0 3.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11 3 4
vertex 11 6 4
vertex 11.0 4.0 3.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11 6 4
vertex 11 6 3
vertex 11.0 4.0 3.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11 6 3
vertex 11 3 3
vertex 11.0 4.0 3.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11 3 3
vertex 11 2 3
vertex 11.0 4.0 3.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11 2 3
vertex 11 2 4
vertex 11.0 4.0 3.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11 3 3
vertex 11 6 3
vertex 11 6 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11 3 3
vertex 11 6 2
vertex 11 3 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11 3 5
vertex 11 6 5
vertex 11 6 4
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 11 3 5
vertex 11 6 4
vertex 11 3 4
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 14 4 7
vertex 14 5 7
vertex 14 5 6
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 14 4 7
vertex 14 5 6
vertex 14 4 6
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 15 2 4
vertex 15 3 4
vertex 15 3 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 15 2 4
vertex 15 3 3
vertex 15 2 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 15 8 3
vertex 15 9 3
vertex 15 9 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 15 8 3
vertex 15 9 2
vertex 15 8 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 15 11 3
vertex 15 12 3
vertex 15 12 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 15 11 3
vertex 15 12 2
vertex 15 11 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 15 14 3
vertex 15 15 3
vertex 15 15 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 15 14 3
vertex 15 15 2
vertex 15 14 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 15 17 3
vertex 15 18 3
vertex 15 18 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 15 17 3
vertex 15 18 2
vertex 15 17 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 19 2 4
vertex 19 3 4
vertex 19 3 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 19 2 4
vertex 19 3 3
vertex 19 2 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 20 5 5
vertex 20 6 5
vertex 20 6 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 20 5 5
vertex 20 6 2
vertex 20 5 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 21 11 6
vertex 21 12 6
vertex 21.0 13.0 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 21 12 6
vertex 21 14 6
vertex 21.0 13.0 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 21 14 6
vertex 21 15 6
vertex 21.0 13.0 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 21 15 6
vertex 21 15 5
vertex 21.0 13.0 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 21 15 5
vertex 21 14 5
vertex 21.0 13.0 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 21 14 5
vertex 21 12 5
vertex 21.0 13.0 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 21 12 5
vertex 21 11 5
vertex 21.0 13.0 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 21 11 5
vertex 21 11 6
vertex 21.0 13.0 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 21 12 5
vertex 21 14 5
vertex 21 14 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 21 12 5
vertex 21 14 2
vertex 21 12 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 21 17 5
vertex 21 18 5
vertex 21 18 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 21 17 5
vertex 21 18 3
vertex 21 17 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 12 11
vertex 22 13 11
vertex 22 13 8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 12 11
vertex 22 13 8
vertex 22 12 8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 16 3
vertex 22 17 3
vertex 22.0 17.5 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 17 3
vertex 22 18 3
vertex 22.0 17.5 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 18 3
vertex 22 19 3
vertex 22.0 17.5 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 19 3
vertex 22 19 2
vertex 22.0 17.5 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 19 2
vertex 22 18 2
vertex 22.0 17.5 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 18 2
vertex 22 17 2
vertex 22.0 17.5 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 17 2
vertex 22 16 2
vertex 22.0 17.5 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 16 2
vertex 22 16 3
vertex 22.0 17.5 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 16 8
vertex 22 17 8
vertex 22.0 16.5 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 17 8
vertex 22 17 5
vertex 22.0 16.5 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 17 5
vertex 22 17 3
vertex 22.0 16.5 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 17 3
vertex 22 16 3
vertex 22.0 16.5 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 16 3
vertex 22 16 8
vertex 22.0 16.5 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 17 8
vertex 22 19 8
vertex 22.0 18.0 6.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 19 8
vertex 22 19 5
vertex 22.0 18.0 6.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 19 5
vertex 22 18 5
vertex 22.0 18.0 6.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 18 5
vertex 22 17 5
vertex 22.0 18.0 6.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 17 5
vertex 22 17 8
vertex 22.0 18.0 6.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 18 5
vertex 22 19 5
vertex 22 19 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22 18 5
vertex 22 19 3
vertex 22 18 3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 23 14 7
vertex 23 15 7
vertex 23.0 15.0 6.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 23 15 7
vertex 23 16 7
vertex 23.0 15.0 6.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 23 16 7
vertex 23 16 6
vertex 23.0 15.0 6.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 23 16 6
vertex 23 15 6
vertex 23.0 15.0 6.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 23 15 6
vertex 23 14 6
vertex 23.0 15.0 6.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 23 14 6
vertex 23 14 7
vertex 23.0 15.0 6.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 23 17 11
vertex 23 18 11
vertex 23 18 10
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 23 17 11
vertex 23 18 10
vertex 23 17 10
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 24 12 8
vertex 24 13 8
vertex 24 13 6
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 24 12 8
vertex 24 13 6
vertex 24 12 6
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 24 17 10
vertex 24 18 10
vertex 24 18 8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 24 17 10
vertex 24 18 8
vertex 24 17 8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 25 15 7
vertex 25 16 7
vertex 25 16 6
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 25 15 7
vertex 25 16 6
vertex 25 15 6
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 28 12 5
vertex 28 14 5
vertex 28 14 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 28 12 5
vertex 28 14 2
vertex 28 12 2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 30 14 3
vertex 30 20 3
vertex 30.0 17.0 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 30 20 3
vertex 30 20 2
vertex 30.0 17.0 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 30 20 2
vertex 30 19 2
vertex 30.0 17.0 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 30 19 2
vertex 30 16 2
vertex 30.0 17.0 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 30 16 2
vertex 30 15 2
vertex 30.0 17.0 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 30 15 2
vertex 30 14 2
vertex 30.0 17.0 2.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 30 14 2
vertex 30 14 3
vertex 30.0 17.0 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2 14 2
vertex 2 16 2
vertex 2.0 17.0 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2 16 2
vertex 2 20 2
vertex 2.0 17.0 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2 20 2
vertex 2 20 3
vertex 2.0 17.0 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2 20 3
vertex 2 14 3
vertex 2.0 17.0 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2 14 3
vertex 2 14 2
vertex 2.0 17.0 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4 12 2
vertex 4 14 2
vertex 4 14 5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 4 12 2
vertex 4 14 5
vertex 4 12 5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5 16 8
vertex 5 19 8
vertex 5 19 9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5 16 8
vertex 5 19 9
vertex 5 16 9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6 15 6
vertex 6 16 6
vertex 6 16 7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6 15 6
vertex 6 16 7
vertex 6 15 7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7 16 8
vertex 7 19 8
vertex 7 19 9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7 16 8
vertex 7 19 9
vertex 7 16 9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8 12 6
vertex 8 13 6
vertex 8 13 8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8 12 6
vertex 8 13 8
vertex 8 12 8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8 15 6
vertex 8 16 6
vertex 8 16 7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 8 15 6
vertex 8 16 7
vertex 8 15 7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 14 6
vertex 9 15 6
vertex 9 15 7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 14 6
vertex 9 15 7
vertex 9 14 7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 16 2
vertex 9 17 2
vertex 9.0 17.5 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 17 2
vertex 9 19 2
vertex 9.0 17.5 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 19 2
vertex 9 19 3
vertex 9.0 17.5 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 19 3
vertex 9 18 3
vertex 9.0 17.5 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 18 3
vertex 9 17 3
vertex 9.0 17.5 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 17 3
vertex 9 16 3
vertex 9.0 17.5 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 16 3
vertex 9 16 2
vertex 9.0 17.5 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 16 3
vertex 9 17 3
vertex 9.0 16.5 6.0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 17 3
vertex 9 17 6
vertex 9.0 16.5 6.0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 17 6
vertex 9 17 9
vertex 9.0 16.5 6.0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 17 9
vertex 9 16 9
vertex 9.0 16.5 6.0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 16 9
vertex 9 16 6
vertex 9.0 16.5 6.0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 16 6
vertex 9 16 3
vertex 9.0 16.5 6.0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 17 6
vertex 9 18 6
vertex 9.0 18.0 7.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 18 6
vertex 9 19 6
vertex 9.0 18.0 7.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 19 6
vertex 9 19 8
vertex 9.0 18.0 7.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 19 8
vertex 9 19 9
vertex 9.0 18.0 7.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 19 9
vertex 9 17 9
vertex 9.0 18.0 7.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 17 9
vertex 9 17 6
vertex 9.0 18.0 7.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 18 3
vertex 9 19 3
vertex 9 19 6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 9 18 3
vertex 9 19 6
vertex 9 18 6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 10 12 8
vertex 10 13 8
vertex 10 13 11
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 10 12 8
vertex 10 13 11
vertex 10 12 11
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 10 17 3
vertex 10 18 3
vertex 10 18 6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 10 17 3
vertex 10 18 6
vertex 10 17 6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 11 11 5
vertex 11 12 5
vertex 11.0 13.0 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 11 12 5
vertex 11 14 5
vertex 11.0 13.0 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 11 14 5
vertex 11 15 5
vertex 11.0 13.0 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 11 15 5
vertex 11 15 6
vertex 11.0 13.0 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 11 15 6
vertex 11 14 6
vertex 11.0 13.0 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 11 14 6
vertex 11 13 6
vertex 11.0 13.0 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 11 13 6
vertex 11 12 6
vertex 11.0 13.0 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 11 12 6
vertex 11 11 6
vertex 11.0 13.0 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 11 11 6
vertex 11 11 5
vertex 11.0 13.0 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 11 12 2
vertex 11 14 2
vertex 11 14 5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 11 12 2
vertex 11 14 5
vertex 11 12 5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 12 5 2
vertex 12 6 2
vertex 12 6 5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 12 5 2
vertex 12 6 5
vertex 12 5 5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 13 2 3
vertex 13 3 3
vertex 13 3 4
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 13 2 3
vertex 13 3 4
vertex 13 2 4
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 17 2 3
vertex 17 3 3
vertex 17 3 4
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 17 2 3
vertex 17 3 4
vertex 17 2 4
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 17 8 2
vertex 17 9 2
vertex 17 9 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 17 8 2
vertex 17 9 3
vertex 17 8 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 17 11 2
vertex 17 12 2
vertex 17 12 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 17 11 2
vertex 17 12 3
vertex 17 11 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 17 14 2
vertex 17 15 2
vertex 17 15 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 17 14 2
vertex 17 15 3
vertex 17 14 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 17 17 2
vertex 17 18 2
vertex 17 18 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 17 17 2
vertex 17 18 3
vertex 17 17 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 18 4 6
vertex 18 5 6
vertex 18 5 7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 18 4 6
vertex 18 5 7
vertex 18 4 7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 21 2 3
vertex 21 3 3
vertex 21.0 4.0 3.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 21 3 3
vertex 21 6 3
vertex 21.0 4.0 3.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 21 6 3
vertex 21 6 4
vertex 21.0 4.0 3.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 21 6 4
vertex 21 3 4
vertex 21.0 4.0 3.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 21 3 4
vertex 21 2 4
vertex 21.0 4.0 3.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 21 2 4
vertex 21 2 3
vertex 21.0 4.0 3.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 21 3 2
vertex 21 6 2
vertex 21 6 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 21 3 2
vertex 21 6 3
vertex 21 3 3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 21 3 4
vertex 21 6 4
vertex 21 6 5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 21 3 4
vertex 21 6 5
vertex 21 3 5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 22 3 5
vertex 22 6 5
vertex 22.0 4.5 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 22 6 5
vertex 22 6 6
vertex 22.0 4.5 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 22 6 6
vertex 22 5 6
vertex 22.0 4.5 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 22 5 6
vertex 22 4 6
vertex 22.0 4.5 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 22 4 6
vertex 22 3 6
vertex 22.0 4.5 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 22 3 6
vertex 22 3 5
vertex 22.0 4.5 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 22 12 2
vertex 22 14 2
vertex 22 14 5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 22 12 2
vertex 22 14 5
vertex 22 12 5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 24 15 6
vertex 24 16 6
vertex 24 16 7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 24 15 6
vertex 24 16 7
vertex 24 15 7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 25 17 8
vertex 25 18 8
vertex 25 18 10
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 25 17 8
vertex 25 18 10
vertex 25 17 10
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 26 12 6
vertex 26 13 6
vertex 26 13 8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 26 12 6
vertex 26 13 8
vertex 26 12 8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 26 15 6
vertex 26 16 6
vertex 26 16 7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 26 15 6
vertex 26 16 7
vertex 26 15 7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 26 17 10
vertex 26 18 10
vertex 26 18 11
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 26 17 10
vertex 26 18 11
vertex 26 17 11
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 14 6
vertex 27 15 6
vertex 27 15 7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 14 6
vertex 27 15 7
vertex 27 14 7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 16 2
vertex 27 19 2
vertex 27.0 17.5 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 19 2
vertex 27 19 3
vertex 27.0 17.5 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 19 3
vertex 27 18 3
vertex 27.0 17.5 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 18 3
vertex 27 17 3
vertex 27.0 17.5 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 17 3
vertex 27 16 3
vertex 27.0 17.5 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 16 3
vertex 27 16 2
vertex 27.0 17.5 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 16 3
vertex 27 17 3
vertex 27.0 16.5 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 17 3
vertex 27 17 6
vertex 27.0 16.5 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 17 6
vertex 27 17 8
vertex 27.0 16.5 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 17 8
vertex 27 16 8
vertex 27.0 16.5 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 16 8
vertex 27 16 6
vertex 27.0 16.5 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 16 6
vertex 27 16 3
vertex 27.0 16.5 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 17 6
vertex 27 18 6
vertex 27.0 18.0 7.0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 18 6
vertex 27 19 6
vertex 27.0 18.0 7.0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 19 6
vertex 27 19 8
vertex 27.0 18.0 7.0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 19 8
vertex 27 18 8
vertex 27.0 18.0 7.0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 18 8
vertex 27 17 8
vertex 27.0 18.0 7.0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 17 8
vertex 27 17 6
vertex 27.0 18.0 7.0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 18 3
vertex 27 19 3
vertex 27 19 6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 27 18 3
vertex 27 19 6
vertex 27 18 6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 28 12 8
vertex 28 13 8
vertex 28 13 11
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 28 12 8
vertex 28 13 11
vertex 28 12 11
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 28 17 3
vertex 28 18 3
vertex 28 18 6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 28 17 3
vertex 28 18 6
vertex 28 17 6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 29 11 5
vertex 29 12 5
vertex 29.0 13.0 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 29 12 5
vertex 29 14 5
vertex 29.0 13.0 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 29 14 5
vertex 29 15 5
vertex 29.0 13.0 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 29 15 5
vertex 29 15 6
vertex 29.0 13.0 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 29 15 6
vertex 29 14 6
vertex 29.0 13.0 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 29 14 6
vertex 29 13 6
vertex 29.0 13.0 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 29 13 6
vertex 29 12 6
vertex 29.0 13.0 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 29 12 6
vertex 29 11 6
vertex 29.0 13.0 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 29 11 6
vertex 29 11 5
vertex 29.0 13.0 5.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 29 12 2
vertex 29 14 2
vertex 29 14 5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 29 12 2
vertex 29 14 5
vertex 29 12 5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 31 1 1
vertex 31 22 1
vertex 31.0 11.5 1.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 31 22 1
vertex 31 22 2
vertex 31.0 11.5 1.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 31 22 2
vertex 31 21 2
vertex 31.0 11.5 1.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 31 21 2
vertex 31 14 2
vertex 31.0 11.5 1.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 31 14 2
vertex 31 12 2
vertex 31.0 11.5 1.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 31 12 2
vertex 31 11 2
vertex 31.0 11.5 1.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 31 11 2
vertex 31 9 2
vertex 31.0 11.5 1.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 31 9 2
vertex 31 8 2
vertex 31.0 11.5 1.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 31 8 2
vertex 31 6 2
vertex 31.0 11.5 1.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 31 6 2
vertex 31 3 2
vertex 31.0 11.5 1.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 31 3 2
vertex 31 1 2
vertex 31.0 11.5 1.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 31 1 2
vertex 31 1 1
vertex 31.0 11.5 1.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 31 14 2
vertex 31 21 2
vertex 31.0 17.5 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 31 21 2
vertex 31 21 3
vertex 31.0 17.5 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 31 21 3
vertex 31 20 3
vertex 31.0 17.5 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 31 20 3
vertex 31 14 3
vertex 31.0 17.5 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 31 14 3
vertex 31 14 2
vertex 31.0 17.5 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 32 0 0
vertex 32 23 0
vertex 32.0 11.5 0.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 32 23 0
vertex 32 23 1
vertex 32.0 11.5 0.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 32 23 1
vertex 32 22 1
vertex 32.0 11.5 0.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 32 22 1
vertex 32 1 1
vertex 32.0 11.5 0.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 32 1 1
vertex 32 0 1
vertex 32.0 11.5 0.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 32 0 1
vertex 32 0 0
vertex 32.0 11.5 0.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 32 0 0
vertex 32 0 1
vertex 0 0 1
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 32 0 0
vertex 0 0 1
vertex 0 0 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 31 1 1
vertex 31 1 2
vertex 1 1 2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 31 1 1
vertex 1 1 2
vertex 1 1 1
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 13 2 3
vertex 13 2 4
vertex 11 2 4
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 13 2 3
vertex 11 2 4
vertex 11 2 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 17 2 3
vertex 17 2 4
vertex 15 2 4
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 17 2 3
vertex 15 2 4
vertex 15 2 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 21 2 3
vertex 21 2 4
vertex 19 2 4
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 21 2 3
vertex 19 2 4
vertex 19 2 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 21 3 2
vertex 21 3 3
vertex 16.0 3.0 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 21 3 3
vertex 19 3 3
vertex 16.0 3.0 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 19 3 3
vertex 17 3 3
vertex 16.0 3.0 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 17 3 3
vertex 15 3 3
vertex 16.0 3.0 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 15 3 3
vertex 13 3 3
vertex 16.0 3.0 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 13 3 3
vertex 11 3 3
vertex 16.0 3.0 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 11 3 3
vertex 11 3 2
vertex 16.0 3.0 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 11 3 2
vertex 21 3 2
vertex 16.0 3.0 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 15 3 3
vertex 15 3 4
vertex 14.0 3.0 4.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 15 3 4
vertex 15 3 6
vertex 14.0 3.0 4.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 15 3 6
vertex 13 3 6
vertex 14.0 3.0 4.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 13 3 6
vertex 13 3 4
vertex 14.0 3.0 4.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 13 3 4
vertex 13 3 3
vertex 14.0 3.0 4.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 13 3 3
vertex 15 3 3
vertex 14.0 3.0 4.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 19 3 3
vertex 19 3 4
vertex 18.0 3.0 4.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 19 3 4
vertex 19 3 6
vertex 18.0 3.0 4.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 19 3 6
vertex 17 3 6
vertex 18.0 3.0 4.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 17 3 6
vertex 17 3 4
vertex 18.0 3.0 4.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 17 3 4
vertex 17 3 3
vertex 18.0 3.0 4.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 17 3 3
vertex 19 3 3
vertex 18.0 3.0 4.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 13 3 4
vertex 13 3 6
vertex 12.0 3.0 5.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 13 3 6
vertex 11 3 6
vertex 12.0 3.0 5.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 11 3 6
vertex 11 3 5
vertex 12.0 3.0 5.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 11 3 5
vertex 11 3 4
vertex 12.0 3.0 5.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 11 3 4
vertex 13 3 4
vertex 12.0 3.0 5.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 17 3 4
vertex 17 3 6
vertex 15 3 6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 17 3 4
vertex 15 3 6
vertex 15 3 4
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 21 3 4
vertex 21 3 5
vertex 20.0 3.0 5.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 21 3 5
vertex 21 3 6
vertex 20.0 3.0 5.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 21 3 6
vertex 19 3 6
vertex 20.0 3.0 5.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 19 3 6
vertex 19 3 4
vertex 20.0 3.0 5.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 19 3 4
vertex 21 3 4
vertex 20.0 3.0 5.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 11 3 5
vertex 11 3 6
vertex 10 3 6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 11 3 5
vertex 10 3 6
vertex 10 3 5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 22 3 5
vertex 22 3 6
vertex 21 3 6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 22 3 5
vertex 21 3 6
vertex 21 3 5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 18 4 6
vertex 18 4 7
vertex 14 4 7
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 18 4 6
vertex 14 4 7
vertex 14 4 6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 17 8 2
vertex 17 8 3
vertex 15 8 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 17 8 2
vertex 15 8 3
vertex 15 8 2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 17 11 2
vertex 17 11 3
vertex 15 11 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 17 11 2
vertex 15 11 3
vertex 15 11 2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 11 11 5
vertex 11 11 6
vertex 3 11 6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 11 11 5
vertex 3 11 6
vertex 3 11 5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 29 11 5
vertex 29 11 6
vertex 21 11 6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 29 11 5
vertex 21 11 6
vertex 21 11 5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4 12 2
vertex 4 12 5
vertex 3 12 5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4 12 2
vertex 3 12 5
vertex 3 12 2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 11 12 2
vertex 11 12 5
vertex 10 12 5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 11 12 2
vertex 10 12 5
vertex 10 12 2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 22 12 2
vertex 22 12 5
vertex 21 12 5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 22 12 2
vertex 21 12 5
vertex 21 12 2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 29 12 2
vertex 29 12 5
vertex 28 12 5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 29 12 2
vertex 28 12 5
vertex 28 12 2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8 12 6
vertex 8 12 8
vertex 7.0 12.0 8.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8 12 8
vertex 8 12 11
vertex 7.0 12.0 8.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8 12 11
vertex 6 12 11
vertex 7.0 12.0 8.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6 12 11
vertex 6 12 8
vertex 7.0 12.0 8.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6 12 8
vertex 6 12 6
vertex 7.0 12.0 8.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6 12 6
vertex 8 12 6
vertex 7.0 12.0 8.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 26 12 6
vertex 26 12 8
vertex 25.0 12.0 8.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 26 12 8
vertex 26 12 11
vertex 25.0 12.0 8.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 26 12 11
vertex 24 12 11
vertex 25.0 12.0 8.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 24 12 11
vertex 24 12 8
vertex 25.0 12.0 8.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 24 12 8
vertex 24 12 6
vertex 25.0 12.0 8.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 24 12 6
vertex 26 12 6
vertex 25.0 12.0 8.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6 12 8
vertex 6 12 11
vertex 4 12 11
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6 12 8
vertex 4 12 11
vertex 4 12 8
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10 12 8
vertex 10 12 11
vertex 8 12 11
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10 12 8
vertex 8 12 11
vertex 8 12 8
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 24 12 8
vertex 24 12 11
vertex 22 12 11
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 24 12 8
vertex 22 12 11
vertex 22 12 8
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 28 12 8
vertex 28 12 11
vertex 26 12 11
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 28 12 8
vertex 26 12 11
vertex 26 12 8
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2 14 2
vertex 2 14 3
vertex 1 14 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2 14 2
vertex 1 14 3
vertex 1 14 2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 17 14 2
vertex 17 14 3
vertex 15 14 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 17 14 2
vertex 15 14 3
vertex 15 14 2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 31 14 2
vertex 31 14 3
vertex 30 14 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 31 14 2
vertex 30 14 3
vertex 30 14 2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9 14 6
vertex 9 14 7
vertex 7.0 14.0 6.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9 14 7
vertex 5 14 7
vertex 7.0 14.0 6.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5 14 7
vertex 5 14 6
vertex 7.0 14.0 6.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5 14 6
vertex 6 14 6
vertex 7.0 14.0 6.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6 14 6
vertex 9 14 6
vertex 7.0 14.0 6.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 27 14 6
vertex 27 14 7
vertex 25.0 14.0 6.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 27 14 7
vertex 23 14 7
vertex 25.0 14.0 6.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 23 14 7
vertex 23 14 6
vertex 25.0 14.0 6.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 23 14 6
vertex 24 14 6
vertex 25.0 14.0 6.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 24 14 6
vertex 27 14 6
vertex 25.0 14.0 6.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5 16 2
vertex 5 16 6
vertex 4.5 16.0 5.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5 16 6
vertex 5 16 7
vertex 4.5 16.0 5.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5 16 7
vertex 5 16 8
vertex 4.5 16.0 5.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5 16 8
vertex 5 16 9
vertex 4.5 16.0 5.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5 16 9
vertex 4 16 9
vertex 4.5 16.0 5.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4 16 9
vertex 4 16 3
vertex 4.5 16.0 5.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4 16 3
vertex 4 16 2
vertex 4.5 16.0 5.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4 16 2
vertex 5 16 2
vertex 4.5 16.0 5.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9 16 2
vertex 9 16 3
vertex 7.0 16.0 4.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9 16 3
vertex 9 16 6
vertex 7.0 16.0 4.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9 16 6
vertex 8 16 6
vertex 7.0 16.0 4.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8 16 6
vertex 7 16 6
vertex 7.0 16.0 4.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7 16 6
vertex 6 16 6
vertex 7.0 16.0 4.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6 16 6
vertex 5 16 6
vertex 7.0 16.0 4.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5 16 6
vertex 5 16 2
vertex 7.0 16.0 4.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5 16 2
vertex 9 16 2
vertex 7.0 16.0 4.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 23 16 2
vertex 23 16 6
vertex 22.5 16.0 5.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 23 16 6
vertex 23 16 7
vertex 22.5 16.0 5.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 23 16 7
vertex 23 16 8
vertex 22.5 16.0 5.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 23 16 8
vertex 22 16 8
vertex 22.5 16.0 5.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 22 16 8
vertex 22 16 3
vertex 22.5 16.0 5.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 22 16 3
vertex 22 16 2
vertex 22.5 16.0 5.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 22 16 2
vertex 23 16 2
vertex 22.5 16.0 5.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 27 16 2
vertex 27 16 3
vertex 25.0 16.0 4.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 27 16 3
vertex 27 16 6
vertex 25.0 16.0 4.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 27 16 6
vertex 26 16 6
vertex 25.0 16.0 4.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 26 16 6
vertex 25 16 6
vertex 25.0 16.0 4.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 25 16 6
vertex 24 16 6
vertex 25.0 16.0 4.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 24 16 6
vertex 23 16 6
vertex 25.0 16.0 4.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 23 16 6
vertex 23 16 2
vertex 25.0 16.0 4.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 23 16 2
vertex 27 16 2
vertex 25.0 16.0 4.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7 16 6
vertex 7 16 7
vertex 6.5 16.0 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7 16 7
vertex 7 16 8
vertex 6.5 16.0 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7 16 8
vertex 7 16 9
vertex 6.5 16.0 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7 16 9
vertex 6 16 9
vertex 6.5 16.0 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6 16 9
vertex 6 16 8
vertex 6.5 16.0 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6 16 8
vertex 6 16 7
vertex 6.5 16.0 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6 16 7
vertex 6 16 6
vertex 6.5 16.0 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6 16 6
vertex 7 16 6
vertex 6.5 16.0 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9 16 6
vertex 9 16 9
vertex 8.5 16.0 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9 16 9
vertex 8 16 9
vertex 8.5 16.0 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8 16 9
vertex 8 16 8
vertex 8.5 16.0 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8 16 8
vertex 8 16 7
vertex 8.5 16.0 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8 16 7
vertex 8 16 6
vertex 8.5 16.0 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8 16 6
vertex 9 16 6
vertex 8.5 16.0 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 25 16 6
vertex 25 16 7
vertex 24.5 16.0 7.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 25 16 7
vertex 25 16 8
vertex 24.5 16.0 7.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 25 16 8
vertex 24 16 8
vertex 24.5 16.0 7.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 24 16 8
vertex 24 16 7
vertex 24.5 16.0 7.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 24 16 7
vertex 24 16 6
vertex 24.5 16.0 7.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 24 16 6
vertex 25 16 6
vertex 24.5 16.0 7.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 27 16 6
vertex 27 16 8
vertex 26.5 16.0 7.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 27 16 8
vertex 26 16 8
vertex 26.5 16.0 7.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 26 16 8
vertex 26 16 7
vertex 26.5 16.0 7.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 26 16 7
vertex 26 16 6
vertex 26.5 16.0 7.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 26 16 6
vertex 27 16 6
vertex 26.5 16.0 7.0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6 16 7
vertex 6 16 8
vertex 5 16 8
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6 16 7
vertex 5 16 8
vertex 5 16 7
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8 16 7
vertex 8 16 8
vertex 7 16 8
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8 16 7
vertex 7 16 8
vertex 7 16 7
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 24 16 7
vertex 24 16 8
vertex 23 16 8
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 24 16 7
vertex 23 16 8
vertex 23 16 7
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 26 16 7
vertex 26 16 8
vertex 25 16 8
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 26 16 7
vertex 25 16 8
vertex 25 16 7
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 17 17 2
vertex 17 17 3
vertex 15 17 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 17 17 2
vertex 15 17 3
vertex 15 17 2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4 17 3
vertex 4 17 5
vertex 3 17 5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4 17 3
vertex 3 17 5
vertex 3 17 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10 17 3
vertex 10 17 6
vertex 9 17 6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10 17 3
vertex 9 17 6
vertex 9 17 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 22 17 3
vertex 22 17 5
vertex 21 17 5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 22 17 3
vertex 21 17 5
vertex 21 17 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 28 17 3
vertex 28 17 6
vertex 27 17 6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 28 17 3
vertex 27 17 6
vertex 27 17 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 25 17 8
vertex 25 17 10
vertex 24.5 17.0 9.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 25 17 10
vertex 25 17 11
vertex 24.5 17.0 9.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 25 17 11
vertex 24 17 11
vertex 24.5 17.0 9.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 24 17 11
vertex 24 17 10
vertex 24.5 17.0 9.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 24 17 10
vertex 24 17 8
vertex 24.5 17.0 9.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 24 17 8
vertex 25 17 8
vertex 24.5 17.0 9.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 24 17 10
vertex 24 17 11
vertex 23 17 11
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 24 17 10
vertex 23 17 11
vertex 23 17 10
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 26 17 10
vertex 26 17 11
vertex 25 17 11
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 26 17 10
vertex 25 17 11
vertex 25 17 10
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 30 20 2
vertex 30 20 3
vertex 16.0 20.0 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 30 20 3
vertex 2 20 3
vertex 16.0 20.0 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2 20 3
vertex 2 20 2
vertex 16.0 20.0 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2 20 2
vertex 4 20 2
vertex 16.0 20.0 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4 20 2
vertex 30 20 2
vertex 16.0 20.0 2.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12 5 2
vertex 12 5 5
vertex 20 5 5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12 5 2
vertex 20 5 5
vertex 20 5 2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 14 5 6
vertex 14 5 7
vertex 18 5 7
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 14 5 6
vertex 18 5 7
vertex 18 5 6
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 11 6 2
vertex 11 6 3
vertex 11.5 6.0 4.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 11 6 3
vertex 11 6 4
vertex 11.5 6.0 4.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 11 6 4
vertex 11 6 5
vertex 11.5 6.0 4.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 11 6 5
vertex 11 6 6
vertex 11.5 6.0 4.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 11 6 6
vertex 12 6 6
vertex 11.5 6.0 4.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12 6 6
vertex 12 6 5
vertex 11.5 6.0 4.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12 6 5
vertex 12 6 2
vertex 11.5 6.0 4.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12 6 2
vertex 11 6 2
vertex 11.5 6.0 4.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 20 6 2
vertex 20 6 5
vertex 20.5 6.0 4.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 20 6 5
vertex 20 6 6
vertex 20.5 6.0 4.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 20 6 6
vertex 21 6 6
vertex 20.5 6.0 4.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 21 6 6
vertex 21 6 5
vertex 20.5 6.0 4.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 21 6 5
vertex 21 6 4
vertex 20.5 6.0 4.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 21 6 4
vertex 21 6 3
vertex 20.5 6.0 4.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 21 6 3
vertex 21 6 2
vertex 20.5 6.0 4.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 21 6 2
vertex 20 6 2
vertex 20.5 6.0 4.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10 6 5
vertex 10 6 6
vertex 11 6 6
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10 6 5
vertex 11 6 6
vertex 11 6 5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12 6 5
vertex 12 6 6
vertex 16.0 6.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12 6 6
vertex 14 6 6
vertex 16.0 6.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 14 6 6
vertex 20 6 6
vertex 16.0 6.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 20 6 6
vertex 20 6 5
vertex 16.0 6.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 20 6 5
vertex 12 6 5
vertex 16.0 6.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 21 6 5
vertex 21 6 6
vertex 22 6 6
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 21 6 5
vertex 22 6 6
vertex 22 6 5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 15 9 2
vertex 15 9 3
vertex 17 9 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 15 9 2
vertex 17 9 3
vertex 17 9 2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 15 12 2
vertex 15 12 3
vertex 17 12 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 15 12 2
vertex 17 12 3
vertex 17 12 2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6 13 6
vertex 6 13 8
vertex 7.0 13.0 8.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6 13 8
vertex 6 13 11
vertex 7.0 13.0 8.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6 13 11
vertex 8 13 11
vertex 7.0 13.0 8.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8 13 11
vertex 8 13 8
vertex 7.0 13.0 8.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8 13 8
vertex 8 13 6
vertex 7.0 13.0 8.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8 13 6
vertex 6 13 6
vertex 7.0 13.0 8.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 24 13 6
vertex 24 13 8
vertex 25.0 13.0 8.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 24 13 8
vertex 24 13 11
vertex 25.0 13.0 8.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 24 13 11
vertex 26 13 11
vertex 25.0 13.0 8.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 26 13 11
vertex 26 13 8
vertex 25.0 13.0 8.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 26 13 8
vertex 26 13 6
vertex 25.0 13.0 8.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 26 13 6
vertex 24 13 6
vertex 25.0 13.0 8.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4 13 8
vertex 4 13 11
vertex 6 13 11
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4 13 8
vertex 6 13 11
vertex 6 13 8
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8 13 8
vertex 8 13 11
vertex 10 13 11
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8 13 8
vertex 10 13 11
vertex 10 13 8
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 22 13 8
vertex 22 13 11
vertex 24 13 11
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 22 13 8
vertex 24 13 11
vertex 24 13 8
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 26 13 8
vertex 26 13 11
vertex 28 13 11
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 26 13 8
vertex 28 13 11
vertex 28 13 8
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3 14 2
vertex 3 14 5
vertex 4 14 5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3 14 2
vertex 4 14 5
vertex 4 14 2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10 14 2
vertex 10 14 5
vertex 11 14 5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10 14 2
vertex 11 14 5
vertex 11 14 2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 21 14 2
vertex 21 14 5
vertex 22 14 5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 21 14 2
vertex 22 14 5
vertex 22 14 2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 28 14 2
vertex 28 14 5
vertex 29 14 5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 28 14 2
vertex 29 14 5
vertex 29 14 2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 15 15 2
vertex 15 15 3
vertex 17 15 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 15 15 2
vertex 17 15 3
vertex 17 15 2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3 15 5
vertex 3 15 6
vertex 7.0 15.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3 15 6
vertex 5 15 6
vertex 7.0 15.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5 15 6
vertex 6 15 6
vertex 7.0 15.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6 15 6
vertex 7 15 6
vertex 7.0 15.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7 15 6
vertex 8 15 6
vertex 7.0 15.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8 15 6
vertex 9 15 6
vertex 7.0 15.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9 15 6
vertex 11 15 6
vertex 7.0 15.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 11 15 6
vertex 11 15 5
vertex 7.0 15.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 11 15 5
vertex 3 15 5
vertex 7.0 15.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 21 15 5
vertex 21 15 6
vertex 25.0 15.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 21 15 6
vertex 23 15 6
vertex 25.0 15.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 23 15 6
vertex 24 15 6
vertex 25.0 15.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 24 15 6
vertex 25 15 6
vertex 25.0 15.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 25 15 6
vertex 26 15 6
vertex 25.0 15.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 26 15 6
vertex 27 15 6
vertex 25.0 15.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 27 15 6
vertex 29 15 6
vertex 25.0 15.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 29 15 6
vertex 29 15 5
vertex 25.0 15.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 29 15 5
vertex 21 15 5
vertex 25.0 15.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6 15 6
vertex 6 15 7
vertex 7 15 7
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6 15 6
vertex 7 15 7
vertex 7 15 6
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8 15 6
vertex 8 15 7
vertex 9 15 7
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8 15 6
vertex 9 15 7
vertex 9 15 6
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 24 15 6
vertex 24 15 7
vertex 25 15 7
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 24 15 6
vertex 25 15 7
vertex 25 15 6
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 26 15 6
vertex 26 15 7
vertex 27 15 7
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 26 15 6
vertex 27 15 7
vertex 27 15 6
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 15 18 2
vertex 15 18 3
vertex 17 18 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 15 18 2
vertex 17 18 3
vertex 17 18 2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3 18 3
vertex 3 18 5
vertex 4 18 5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3 18 3
vertex 4 18 5
vertex 4 18 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9 18 3
vertex 9 18 6
vertex 10 18 6
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9 18 3
vertex 10 18 6
vertex 10 18 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 21 18 3
vertex 21 18 5
vertex 22 18 5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 21 18 3
vertex 22 18 5
vertex 22 18 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 27 18 3
vertex 27 18 6
vertex 28 18 6
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 27 18 3
vertex 28 18 6
vertex 28 18 3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 24 18 8
vertex 24 18 10
vertex 24.5 18.0 9.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 24 18 10
vertex 24 18 11
vertex 24.5 18.0 9.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 24 18 11
vertex 25 18 11
vertex 24.5 18.0 9.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 25 18 11
vertex 25 18 10
vertex 24.5 18.0 9.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 25 18 10
vertex 25 18 8
vertex 24.5 18.0 9.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 25 18 8
vertex 24 18 8
vertex 24.5 18.0 9.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 23 18 10
vertex 23 18 11
vertex 24 18 11
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 23 18 10
vertex 24 18 11
vertex 24 18 10
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 25 18 10
vertex 25 18 11
vertex 26 18 11
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 25 18 10
vertex 26 18 11
vertex 26 18 10
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4 19 2
vertex 4 19 3
vertex 4.5 19.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4 19 3
vertex 4 19 5
vertex 4.5 19.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4 19 5
vertex 4 19 9
vertex 4.5 19.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4 19 9
vertex 5 19 9
vertex 4.5 19.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5 19 9
vertex 5 19 8
vertex 4.5 19.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5 19 8
vertex 5 19 2
vertex 4.5 19.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5 19 2
vertex 4 19 2
vertex 4.5 19.0 5.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5 19 2
vertex 5 19 8
vertex 7.0 19.0 5.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5 19 8
vertex 6 19 8
vertex 7.0 19.0 5.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6 19 8
vertex 7 19 8
vertex 7.0 19.0 5.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7 19 8
vertex 8 19 8
vertex 7.0 19.0 5.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8 19 8
vertex 9 19 8
vertex 7.0 19.0 5.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9 19 8
vertex 9 19 6
vertex 7.0 19.0 5.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9 19 6
vertex 9 19 3
vertex 7.0 19.0 5.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9 19 3
vertex 9 19 2
vertex 7.0 19.0 5.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9 19 2
vertex 5 19 2
vertex 7.0 19.0 5.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 22 19 2
vertex 22 19 3
vertex 24.5 19.0 5.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 22 19 3
vertex 22 19 5
vertex 24.5 19.0 5.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 22 19 5
vertex 22 19 8
vertex 24.5 19.0 5.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 22 19 8
vertex 24 19 8
vertex 24.5 19.0 5.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 24 19 8
vertex 27 19 8
vertex 24.5 19.0 5.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 27 19 8
vertex 27 19 6
vertex 24.5 19.0 5.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 27 19 6
vertex 27 19 3
vertex 24.5 19.0 5.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 27 19 3
vertex 27 19 2
vertex 24.5 19.0 5.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 27 19 2
vertex 22 19 2
vertex 24.5 19.0 5.0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6 19 8
vertex 6 19 9
vertex 7 19 9
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6 19 8
vertex 7 19 9
vertex 7 19 8
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8 19 8
vertex 8 19 9
vertex 9 19 9
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8 19 8
vertex 9 19 9
vertex 9 19 8
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1 21 2
vertex 1 21 3
vertex 16.0 21.0 2.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1 21 3
vertex 2 21 3
vertex 16.0 21.0 2.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2 21 3
vertex 31 21 3
vertex 16.0 21.0 2.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 31 21 3
vertex 31 21 2
vertex 16.0 21.0 2.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 31 21 2
vertex 1 21 2
vertex 16.0 21.0 2.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1 22 1
vertex 1 22 2
vertex 31 22 2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1 22 1
vertex 31 22 2
vertex 31 22 1
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0 23 0
vertex 0 23 1
vertex 16.0 23.0 0.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 0 23 1
vertex 1 23 1
vertex 16.0 23.0 0.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1 23 1
vertex 32 23 1
vertex 16.0 23.0 0.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 32 23 1
vertex 32 23 0
vertex 16.0 23.0 0.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 32 23 0
vertex 0 23 0
vertex 16.0 23.0 0.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0 23 0
vertex 32 23 0
vertex 32 0 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0 23 0
vertex 32 0 0
vertex 0 0 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3 18 3
vertex 4 18 3
vertex 4 17 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3 18 3
vertex 4 17 3
vertex 3 17 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9 18 3
vertex 10 18 3
vertex 10 17 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9 18 3
vertex 10 17 3
vertex 9 17 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11 3 3
vertex 13 3 3
vertex 13 2 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11 3 3
vertex 13 2 3
vertex 11 2 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15 3 3
vertex 17 3 3
vertex 17 2 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 15 3 3
vertex 17 2 3
vertex 15 2 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 19 3 3
vertex 21 3 3
vertex 21 2 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 19 3 3
vertex 21 2 3
vertex 19 2 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21 18 3
vertex 22 18 3
vertex 22 17 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21 18 3
vertex 22 17 3
vertex 21 17 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 27 18 3
vertex 28 18 3
vertex 28 17 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 27 18 3
vertex 28 17 3
vertex 27 17 3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3 12 5
vertex 4 12 5
vertex 7.0 11.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4 12 5
vertex 10 12 5
vertex 7.0 11.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10 12 5
vertex 11 12 5
vertex 7.0 11.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11 12 5
vertex 11 11 5
vertex 7.0 11.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11 11 5
vertex 3 11 5
vertex 7.0 11.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3 11 5
vertex 3 12 5
vertex 7.0 11.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3 15 5
vertex 11 15 5
vertex 7.0 14.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11 15 5
vertex 11 14 5
vertex 7.0 14.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11 14 5
vertex 10 14 5
vertex 7.0 14.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10 14 5
vertex 4 14 5
vertex 7.0 14.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4 14 5
vertex 3 14 5
vertex 7.0 14.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3 14 5
vertex 3 15 5
vertex 7.0 14.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4 14 5
vertex 10 14 5
vertex 10 12 5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4 14 5
vertex 10 12 5
vertex 4 12 5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10 6 5
vertex 11 6 5
vertex 11 3 5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10 6 5
vertex 11 3 5
vertex 10 3 5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12 6 5
vertex 20 6 5
vertex 20 5 5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12 6 5
vertex 20 5 5
vertex 12 5 5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21 6 5
vertex 22 6 5
vertex 22 3 5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21 6 5
vertex 22 3 5
vertex 21 3 5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21 12 5
vertex 22 12 5
vertex 25.0 11.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22 12 5
vertex 28 12 5
vertex 25.0 11.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 28 12 5
vertex 29 12 5
vertex 25.0 11.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 29 12 5
vertex 29 11 5
vertex 25.0 11.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 29 11 5
vertex 21 11 5
vertex 25.0 11.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21 11 5
vertex 21 12 5
vertex 25.0 11.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21 15 5
vertex 29 15 5
vertex 25.0 14.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 29 15 5
vertex 29 14 5
vertex 25.0 14.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 29 14 5
vertex 28 14 5
vertex 25.0 14.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 28 14 5
vertex 22 14 5
vertex 25.0 14.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22 14 5
vertex 21 14 5
vertex 25.0 14.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21 14 5
vertex 21 15 5
vertex 25.0 14.5 5.0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22 14 5
vertex 28 14 5
vertex 28 12 5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22 14 5
vertex 28 12 5
vertex 22 12 5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5 16 6
vertex 6 16 6
vertex 6 15 6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 5 16 6
vertex 6 15 6
vertex 5 15 6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7 16 6
vertex 8 16 6
vertex 8 15 6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7 16 6
vertex 8 15 6
vertex 7 15 6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 23 16 6
vertex 24 16 6
vertex 24 15 6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 23 16 6
vertex 24 15 6
vertex 23 15 6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 25 16 6
vertex 26 16 6
vertex 26 15 6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 25 16 6
vertex 26 15 6
vertex 25 15 6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4 13 8
vertex 6 13 8
vertex 6 12 8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4 13 8
vertex 6 12 8
vertex 4 12 8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8 13 8
vertex 10 13 8
vertex 10 12 8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 8 13 8
vertex 10 12 8
vertex 8 12 8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22 13 8
vertex 24 13 8
vertex 24 12 8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22 13 8
vertex 24 12 8
vertex 22 12 8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26 13 8
vertex 28 13 8
vertex 28 12 8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26 13 8
vertex 28 12 8
vertex 26 12 8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 23 18 10
vertex 24 18 10
vertex 24 17 10
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 23 18 10
vertex 24 17 10
vertex 23 17 10
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 25 18 10
vertex 26 18 10
vertex 26 17 10
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 25 18 10
vertex 26 17 10
vertex 25 17 10
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0 0 1
vertex 32 0 1
vertex 16.0 0.5 1.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 32 0 1
vertex 32 1 1
vertex 16.0 0.5 1.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 32 1 1
vertex 31 1 1
vertex 16.0 0.5 1.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31 1 1
vertex 1 1 1
vertex 16.0 0.5 1.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 1 1
vertex 0 1 1
vertex 16.0 0.5 1.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0 1 1
vertex 0 0 1
vertex 16.0 0.5 1.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0 1 1
vertex 1 1 1
vertex 0.5 12.0 1.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 1 1
vertex 1 22 1
vertex 0.5 12.0 1.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 22 1
vertex 1 23 1
vertex 0.5 12.0 1.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 23 1
vertex 0 23 1
vertex 0.5 12.0 1.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0 23 1
vertex 0 1 1
vertex 0.5 12.0 1.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 22 1
vertex 31 22 1
vertex 16.5 22.5 1.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31 22 1
vertex 32 22 1
vertex 16.5 22.5 1.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 32 22 1
vertex 32 23 1
vertex 16.5 22.5 1.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 32 23 1
vertex 1 23 1
vertex 16.5 22.5 1.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 23 1
vertex 1 22 1
vertex 16.5 22.5 1.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31 1 1
vertex 32 1 1
vertex 32 22 1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31 1 1
vertex 32 22 1
vertex 31 22 1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 1 2
vertex 31 1 2
vertex 16.0 2.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31 1 2
vertex 31 3 2
vertex 16.0 2.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31 3 2
vertex 21 3 2
vertex 16.0 2.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21 3 2
vertex 11 3 2
vertex 16.0 2.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 3 2
vertex 1 3 2
vertex 16.0 2.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 3 2
vertex 1 1 2
vertex 16.0 2.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 3 2
vertex 11 3 2
vertex 6.0 7.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 3 2
vertex 11 6 2
vertex 6.0 7.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 6 2
vertex 11 8 2
vertex 6.0 7.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 8 2
vertex 11 12 2
vertex 6.0 7.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 12 2
vertex 10 12 2
vertex 6.0 7.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 10 12 2
vertex 4 12 2
vertex 6.0 7.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4 12 2
vertex 3 12 2
vertex 6.0 7.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3 12 2
vertex 1 12 2
vertex 6.0 7.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 12 2
vertex 1 3 2
vertex 6.0 7.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 12 2
vertex 3 12 2
vertex 2.0 13.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3 12 2
vertex 3 14 2
vertex 2.0 13.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3 14 2
vertex 2 14 2
vertex 2.0 13.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2 14 2
vertex 1 14 2
vertex 2.0 13.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 14 2
vertex 1 12 2
vertex 2.0 13.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 21 2
vertex 31 21 2
vertex 31 22 2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 21 2
vertex 31 22 2
vertex 1 22 2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2 14 2
vertex 3 14 2
vertex 8.5 15.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3 14 2
vertex 4 14 2
vertex 8.5 15.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4 14 2
vertex 10 14 2
vertex 8.5 15.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 10 14 2
vertex 11 14 2
vertex 8.5 15.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 14 2
vertex 15 14 2
vertex 8.5 15.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 14 2
vertex 15 15 2
vertex 8.5 15.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 15 2
vertex 15 16 2
vertex 8.5 15.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 16 2
vertex 9 16 2
vertex 8.5 15.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9 16 2
vertex 5 16 2
vertex 8.5 15.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5 16 2
vertex 4 16 2
vertex 8.5 15.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4 16 2
vertex 2 16 2
vertex 8.5 15.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2 16 2
vertex 2 14 2
vertex 8.5 15.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2 16 2
vertex 4 16 2
vertex 3.0 18.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4 16 2
vertex 4 19 2
vertex 3.0 18.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4 19 2
vertex 4 20 2
vertex 3.0 18.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4 20 2
vertex 2 20 2
vertex 3.0 18.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2 20 2
vertex 2 16 2
vertex 3.0 18.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4 12 2
vertex 10 12 2
vertex 10 14 2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4 12 2
vertex 10 14 2
vertex 4 14 2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4 19 2
vertex 5 19 2
vertex 17.0 19.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5 19 2
vertex 9 19 2
vertex 17.0 19.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9 19 2
vertex 15 19 2
vertex 17.0 19.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 19 2
vertex 22 19 2
vertex 17.0 19.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 19 2
vertex 27 19 2
vertex 17.0 19.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27 19 2
vertex 30 19 2
vertex 17.0 19.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 30 19 2
vertex 30 20 2
vertex 17.0 19.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 30 20 2
vertex 4 20 2
vertex 17.0 19.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4 20 2
vertex 4 19 2
vertex 17.0 19.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9 16 2
vertex 15 16 2
vertex 15.5 16.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 16 2
vertex 22 16 2
vertex 15.5 16.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 16 2
vertex 22 17 2
vertex 15.5 16.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 17 2
vertex 17 17 2
vertex 15.5 16.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 17 2
vertex 15 17 2
vertex 15.5 16.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 17 2
vertex 9 17 2
vertex 15.5 16.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9 17 2
vertex 9 16 2
vertex 15.5 16.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9 17 2
vertex 15 17 2
vertex 12.0 18.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 17 2
vertex 15 18 2
vertex 12.0 18.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 18 2
vertex 15 19 2
vertex 12.0 18.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 19 2
vertex 9 19 2
vertex 12.0 18.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9 19 2
vertex 9 17 2
vertex 12.0 18.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 6 2
vertex 12 6 2
vertex 21.0 7.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12 6 2
vertex 20 6 2
vertex 21.0 7.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 20 6 2
vertex 21 6 2
vertex 21.0 7.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21 6 2
vertex 31 6 2
vertex 21.0 7.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31 6 2
vertex 31 8 2
vertex 21.0 7.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31 8 2
vertex 17 8 2
vertex 21.0 7.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 8 2
vertex 15 8 2
vertex 21.0 7.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 8 2
vertex 11 8 2
vertex 21.0 7.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 8 2
vertex 11 6 2
vertex 21.0 7.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 8 2
vertex 15 8 2
vertex 13.0 11.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 8 2
vertex 15 9 2
vertex 13.0 11.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 9 2
vertex 15 11 2
vertex 13.0 11.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 11 2
vertex 15 12 2
vertex 13.0 11.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 12 2
vertex 15 14 2
vertex 13.0 11.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 14 2
vertex 11 14 2
vertex 13.0 11.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 14 2
vertex 11 12 2
vertex 13.0 11.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 12 2
vertex 11 8 2
vertex 13.0 11.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12 5 2
vertex 20 5 2
vertex 20 6 2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12 5 2
vertex 20 6 2
vertex 12 6 2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 9 2
vertex 17 9 2
vertex 23.0 10.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 9 2
vertex 31 9 2
vertex 23.0 10.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31 9 2
vertex 31 11 2
vertex 23.0 10.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31 11 2
vertex 17 11 2
vertex 23.0 10.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 11 2
vertex 15 11 2
vertex 23.0 10.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 11 2
vertex 15 9 2
vertex 23.0 10.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 12 2
vertex 17 12 2
vertex 18.0 13.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 12 2
vertex 21 12 2
vertex 18.0 13.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21 12 2
vertex 21 14 2
vertex 18.0 13.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21 14 2
vertex 17 14 2
vertex 18.0 13.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 14 2
vertex 15 14 2
vertex 18.0 13.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 14 2
vertex 15 12 2
vertex 18.0 13.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 15 2
vertex 17 15 2
vertex 22.5 15.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 15 2
vertex 30 15 2
vertex 22.5 15.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 30 15 2
vertex 30 16 2
vertex 22.5 15.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 30 16 2
vertex 27 16 2
vertex 22.5 15.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27 16 2
vertex 23 16 2
vertex 22.5 15.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23 16 2
vertex 22 16 2
vertex 22.5 15.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 16 2
vertex 15 16 2
vertex 22.5 15.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 16 2
vertex 15 15 2
vertex 22.5 15.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 18 2
vertex 17 18 2
vertex 18.5 18.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 18 2
vertex 22 18 2
vertex 18.5 18.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 18 2
vertex 22 19 2
vertex 18.5 18.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 19 2
vertex 15 19 2
vertex 18.5 18.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 19 2
vertex 15 18 2
vertex 18.5 18.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 8 2
vertex 31 8 2
vertex 31 9 2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 8 2
vertex 31 9 2
vertex 17 9 2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 11 2
vertex 31 11 2
vertex 24.0 11.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31 11 2
vertex 31 12 2
vertex 24.0 11.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31 12 2
vertex 29 12 2
vertex 24.0 11.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 29 12 2
vertex 28 12 2
vertex 24.0 11.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 28 12 2
vertex 22 12 2
vertex 24.0 11.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 12 2
vertex 21 12 2
vertex 24.0 11.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21 12 2
vertex 17 12 2
vertex 24.0 11.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 12 2
vertex 17 11 2
vertex 24.0 11.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 14 2
vertex 21 14 2
vertex 23.5 14.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21 14 2
vertex 22 14 2
vertex 23.5 14.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 14 2
vertex 28 14 2
vertex 23.5 14.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 28 14 2
vertex 29 14 2
vertex 23.5 14.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 29 14 2
vertex 30 14 2
vertex 23.5 14.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 30 14 2
vertex 30 15 2
vertex 23.5 14.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 30 15 2
vertex 17 15 2
vertex 23.5 14.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 15 2
vertex 17 14 2
vertex 23.5 14.5 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 17 2
vertex 22 17 2
vertex 22 18 2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 17 2
vertex 22 18 2
vertex 17 18 2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21 3 2
vertex 31 3 2
vertex 31 6 2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21 3 2
vertex 31 6 2
vertex 21 6 2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 12 2
vertex 28 12 2
vertex 28 14 2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 12 2
vertex 28 14 2
vertex 22 14 2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27 16 2
vertex 30 16 2
vertex 30 19 2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27 16 2
vertex 30 19 2
vertex 27 19 2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 29 12 2
vertex 31 12 2
vertex 30.0 13.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31 12 2
vertex 31 14 2
vertex 30.0 13.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31 14 2
vertex 30 14 2
vertex 30.0 13.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 30 14 2
vertex 29 14 2
vertex 30.0 13.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 29 14 2
vertex 29 12 2
vertex 30.0 13.0 2.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 14 3
vertex 2 14 3
vertex 1.5 17.5 3.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2 14 3
vertex 2 20 3
vertex 1.5 17.5 3.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2 20 3
vertex 2 21 3
vertex 1.5 17.5 3.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2 21 3
vertex 1 21 3
vertex 1.5 17.5 3.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 21 3
vertex 1 14 3
vertex 1.5 17.5 3.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2 20 3
vertex 30 20 3
vertex 16.5 20.5 3.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 30 20 3
vertex 31 20 3
vertex 16.5 20.5 3.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31 20 3
vertex 31 21 3
vertex 16.5 20.5 3.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31 21 3
vertex 2 21 3
vertex 16.5 20.5 3.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2 21 3
vertex 2 20 3
vertex 16.5 20.5 3.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 8 3
vertex 17 8 3
vertex 17 9 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 8 3
vertex 17 9 3
vertex 15 9 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 11 3
vertex 17 11 3
vertex 17 12 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 11 3
vertex 17 12 3
vertex 15 12 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 14 3
vertex 17 14 3
vertex 17 15 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 14 3
vertex 17 15 3
vertex 15 15 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 17 3
vertex 17 17 3
vertex 17 18 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 17 3
vertex 17 18 3
vertex 15 18 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 30 14 3
vertex 31 14 3
vertex 31 20 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 30 14 3
vertex 31 20 3
vertex 30 20 3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 2 4
vertex 13 2 4
vertex 13 3 4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 2 4
vertex 13 3 4
vertex 11 3 4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 2 4
vertex 17 2 4
vertex 17 3 4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 2 4
vertex 17 3 4
vertex 15 3 4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 19 2 4
vertex 21 2 4
vertex 21 3 4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 19 2 4
vertex 21 3 4
vertex 19 3 4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3 17 5
vertex 4 17 5
vertex 4 18 5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3 17 5
vertex 4 18 5
vertex 3 18 5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21 17 5
vertex 22 17 5
vertex 22 18 5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21 17 5
vertex 22 18 5
vertex 21 18 5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3 11 6
vertex 11 11 6
vertex 7.0 11.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 11 6
vertex 11 12 6
vertex 7.0 11.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 12 6
vertex 8 12 6
vertex 7.0 11.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8 12 6
vertex 6 12 6
vertex 7.0 11.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6 12 6
vertex 3 12 6
vertex 7.0 11.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3 12 6
vertex 3 11 6
vertex 7.0 11.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3 12 6
vertex 6 12 6
vertex 4.5 13.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6 12 6
vertex 6 13 6
vertex 4.5 13.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6 13 6
vertex 6 14 6
vertex 4.5 13.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6 14 6
vertex 5 14 6
vertex 4.5 13.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5 14 6
vertex 3 14 6
vertex 4.5 13.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3 14 6
vertex 3 12 6
vertex 4.5 13.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3 14 6
vertex 5 14 6
vertex 5 15 6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3 14 6
vertex 5 15 6
vertex 3 15 6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6 13 6
vertex 8 13 6
vertex 8.5 13.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8 13 6
vertex 11 13 6
vertex 8.5 13.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 13 6
vertex 11 14 6
vertex 8.5 13.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 14 6
vertex 9 14 6
vertex 8.5 13.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9 14 6
vertex 6 14 6
vertex 8.5 13.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6 14 6
vertex 6 13 6
vertex 8.5 13.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8 12 6
vertex 11 12 6
vertex 11 13 6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8 12 6
vertex 11 13 6
vertex 8 13 6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9 14 6
vertex 11 14 6
vertex 11 15 6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9 14 6
vertex 11 15 6
vertex 9 15 6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9 17 6
vertex 10 17 6
vertex 10 18 6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9 17 6
vertex 10 18 6
vertex 9 18 6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 10 3 6
vertex 11 3 6
vertex 16.0 3.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 3 6
vertex 13 3 6
vertex 16.0 3.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13 3 6
vertex 15 3 6
vertex 16.0 3.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 15 3 6
vertex 17 3 6
vertex 16.0 3.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 3 6
vertex 19 3 6
vertex 16.0 3.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 19 3 6
vertex 21 3 6
vertex 16.0 3.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21 3 6
vertex 22 3 6
vertex 16.0 3.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 3 6
vertex 22 4 6
vertex 16.0 3.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 4 6
vertex 18 4 6
vertex 16.0 3.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18 4 6
vertex 14 4 6
vertex 16.0 3.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 14 4 6
vertex 10 4 6
vertex 16.0 3.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 10 4 6
vertex 10 3 6
vertex 16.0 3.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 10 4 6
vertex 14 4 6
vertex 12.0 5.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 14 4 6
vertex 14 5 6
vertex 12.0 5.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 14 5 6
vertex 14 6 6
vertex 12.0 5.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 14 6 6
vertex 12 6 6
vertex 12.0 5.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12 6 6
vertex 11 6 6
vertex 12.0 5.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11 6 6
vertex 10 6 6
vertex 12.0 5.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 10 6 6
vertex 10 4 6
vertex 12.0 5.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 14 5 6
vertex 18 5 6
vertex 18.0 5.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18 5 6
vertex 22 5 6
vertex 18.0 5.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 5 6
vertex 22 6 6
vertex 18.0 5.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 6 6
vertex 21 6 6
vertex 18.0 5.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21 6 6
vertex 20 6 6
vertex 18.0 5.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 20 6 6
vertex 14 6 6
vertex 18.0 5.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 14 6 6
vertex 14 5 6
vertex 18.0 5.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18 4 6
vertex 22 4 6
vertex 22 5 6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18 4 6
vertex 22 5 6
vertex 18 5 6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21 11 6
vertex 29 11 6
vertex 25.0 11.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 29 11 6
vertex 29 12 6
vertex 25.0 11.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 29 12 6
vertex 26 12 6
vertex 25.0 11.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26 12 6
vertex 24 12 6
vertex 25.0 11.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 12 6
vertex 21 12 6
vertex 25.0 11.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21 12 6
vertex 21 11 6
vertex 25.0 11.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21 12 6
vertex 24 12 6
vertex 22.5 13.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 12 6
vertex 24 13 6
vertex 22.5 13.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 13 6
vertex 24 14 6
vertex 22.5 13.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 14 6
vertex 23 14 6
vertex 22.5 13.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23 14 6
vertex 21 14 6
vertex 22.5 13.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21 14 6
vertex 21 12 6
vertex 22.5 13.0 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21 14 6
vertex 23 14 6
vertex 23 15 6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21 14 6
vertex 23 15 6
vertex 21 15 6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 13 6
vertex 26 13 6
vertex 26.5 13.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26 13 6
vertex 29 13 6
vertex 26.5 13.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 29 13 6
vertex 29 14 6
vertex 26.5 13.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 29 14 6
vertex 27 14 6
vertex 26.5 13.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27 14 6
vertex 24 14 6
vertex 26.5 13.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 14 6
vertex 24 13 6
vertex 26.5 13.5 6.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26 12 6
vertex 29 12 6
vertex 29 13 6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26 12 6
vertex 29 13 6
vertex 26 13 6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27 14 6
vertex 29 14 6
vertex 29 15 6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27 14 6
vertex 29 15 6
vertex 27 15 6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27 17 6
vertex 28 17 6
vertex 28 18 6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27 17 6
vertex 28 18 6
vertex 27 18 6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5 14 7
vertex 9 14 7
vertex 7.0 14.5 7.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9 14 7
vertex 9 15 7
vertex 7.0 14.5 7.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9 15 7
vertex 8 15 7
vertex 7.0 14.5 7.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8 15 7
vertex 7 15 7
vertex 7.0 14.5 7.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7 15 7
vertex 6 15 7
vertex 7.0 14.5 7.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6 15 7
vertex 5 15 7
vertex 7.0 14.5 7.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5 15 7
vertex 5 14 7
vertex 7.0 14.5 7.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5 15 7
vertex 6 15 7
vertex 6 16 7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5 15 7
vertex 6 16 7
vertex 5 16 7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7 15 7
vertex 8 15 7
vertex 8 16 7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7 15 7
vertex 8 16 7
vertex 7 16 7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 14 4 7
vertex 18 4 7
vertex 18 5 7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 14 4 7
vertex 18 5 7
vertex 14 5 7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23 14 7
vertex 27 14 7
vertex 25.0 14.5 7.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27 14 7
vertex 27 15 7
vertex 25.0 14.5 7.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27 15 7
vertex 26 15 7
vertex 25.0 14.5 7.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26 15 7
vertex 25 15 7
vertex 25.0 14.5 7.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 25 15 7
vertex 24 15 7
vertex 25.0 14.5 7.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 15 7
vertex 23 15 7
vertex 25.0 14.5 7.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23 15 7
vertex 23 14 7
vertex 25.0 14.5 7.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23 15 7
vertex 24 15 7
vertex 24 16 7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23 15 7
vertex 24 16 7
vertex 23 16 7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 25 15 7
vertex 26 15 7
vertex 26 16 7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 25 15 7
vertex 26 16 7
vertex 25 16 7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5 16 8
vertex 6 16 8
vertex 6 19 8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5 16 8
vertex 6 19 8
vertex 5 19 8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7 16 8
vertex 8 16 8
vertex 8 19 8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7 16 8
vertex 8 19 8
vertex 7 19 8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 16 8
vertex 23 16 8
vertex 24.5 16.5 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23 16 8
vertex 24 16 8
vertex 24.5 16.5 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 16 8
vertex 25 16 8
vertex 24.5 16.5 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 25 16 8
vertex 26 16 8
vertex 24.5 16.5 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26 16 8
vertex 27 16 8
vertex 24.5 16.5 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27 16 8
vertex 27 17 8
vertex 24.5 16.5 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27 17 8
vertex 25 17 8
vertex 24.5 16.5 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 25 17 8
vertex 24 17 8
vertex 24.5 16.5 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 17 8
vertex 22 17 8
vertex 24.5 16.5 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 17 8
vertex 22 16 8
vertex 24.5 16.5 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 17 8
vertex 24 17 8
vertex 23.0 18.0 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 17 8
vertex 24 18 8
vertex 23.0 18.0 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 18 8
vertex 24 19 8
vertex 23.0 18.0 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 19 8
vertex 22 19 8
vertex 23.0 18.0 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 19 8
vertex 22 17 8
vertex 23.0 18.0 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 18 8
vertex 25 18 8
vertex 25.5 18.5 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 25 18 8
vertex 27 18 8
vertex 25.5 18.5 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27 18 8
vertex 27 19 8
vertex 25.5 18.5 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27 19 8
vertex 24 19 8
vertex 25.5 18.5 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 19 8
vertex 24 18 8
vertex 25.5 18.5 8.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 25 17 8
vertex 27 17 8
vertex 27 18 8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 25 17 8
vertex 27 18 8
vertex 25 18 8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4 16 9
vertex 5 16 9
vertex 4.5 17.5 9.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5 16 9
vertex 5 19 9
vertex 4.5 17.5 9.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5 19 9
vertex 4 19 9
vertex 4.5 17.5 9.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4 19 9
vertex 4 17 9
vertex 4.5 17.5 9.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4 17 9
vertex 4 16 9
vertex 4.5 17.5 9.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6 16 9
vertex 7 16 9
vertex 7 19 9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6 16 9
vertex 7 19 9
vertex 6 19 9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8 16 9
vertex 9 16 9
vertex 8.5 17.5 9.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9 16 9
vertex 9 17 9
vertex 8.5 17.5 9.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9 17 9
vertex 9 19 9
vertex 8.5 17.5 9.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9 19 9
vertex 8 19 9
vertex 8.5 17.5 9.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8 19 9
vertex 8 16 9
vertex 8.5 17.5 9.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4 12 11
vertex 6 12 11
vertex 7.0 12.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6 12 11
vertex 8 12 11
vertex 7.0 12.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8 12 11
vertex 10 12 11
vertex 7.0 12.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 10 12 11
vertex 10 13 11
vertex 7.0 12.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 10 13 11
vertex 8 13 11
vertex 7.0 12.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8 13 11
vertex 6 13 11
vertex 7.0 12.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6 13 11
vertex 4 13 11
vertex 7.0 12.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4 13 11
vertex 4 12 11
vertex 7.0 12.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 12 11
vertex 24 12 11
vertex 25.0 12.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 12 11
vertex 26 12 11
vertex 25.0 12.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26 12 11
vertex 28 12 11
vertex 25.0 12.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 28 12 11
vertex 28 13 11
vertex 25.0 12.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 28 13 11
vertex 26 13 11
vertex 25.0 12.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26 13 11
vertex 24 13 11
vertex 25.0 12.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 13 11
vertex 22 13 11
vertex 25.0 12.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 13 11
vertex 22 12 11
vertex 25.0 12.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23 17 11
vertex 24 17 11
vertex 24.5 17.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 17 11
vertex 25 17 11
vertex 24.5 17.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 25 17 11
vertex 26 17 11
vertex 24.5 17.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26 17 11
vertex 26 18 11
vertex 24.5 17.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26 18 11
vertex 25 18 11
vertex 24.5 17.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 25 18 11
vertex 24 18 11
vertex 24.5 17.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 18 11
vertex 23 18 11
vertex 24.5 17.5 11.0
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23 18 11
vertex 23 17 11
vertex 24.5 17.5 11.0
endloop
endfacet
endsolid agent_studio
```

</details>

<a href="https://github.com/andretmarques/pixel-agent-pals">
  <picture>
    <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/andretmarques/pixel-agent-pals/main/docs/hero.gif">
    <img src="https://raw.githubusercontent.com/andretmarques/pixel-agent-pals/main/docs/hero.png" width="640" alt="Pixel Agent Pals mascots wave beside tablet and phone views of the studio as an agent visits the front desk.">
  </picture>
</a>

<details>
<summary>See how the Lisbon banner adapts</summary>

Both themes use the same set of 31 locked shapes, including the Pals’ poses. The dark palette is applied after each frame is assembled. Your browser chooses a 13-frame loop or a still for its color scheme and motion settings.

<table>
  <tr><th scope="col">Dusk</th><th scope="col">Night</th></tr>
  <tr>
    <td><img src="lisbon-waterfront-still.webp" alt="Lisbon with a warm dusk sky"></td>
    <td><img src="lisbon-waterfront-dark-still.webp" alt="Lisbon with a deep blue night sky"></td>
  </tr>
</table>

</details>

## More projects

- [**Kinetic**](https://github.com/andretmarques/Kinetic) lets you tune a PC mouse and keyboard for macOS.
- [**Debut**](https://github.com/andretmarques/debut) signs, notarizes, and publishes a Mac app to GitHub with one command.
