# 🎄 Christmas tree of sentences

*"I wrote "Merry Christmas" 12,000 times… till it became a tree."*

A Christmas tree written with **"Merry Christmas"** in 26 languages. Every branch is one long sentence, bent along the branch, and every twig is a shorter sentence growing out of it. The tree writes itself from the bottom up with a glowing pen, then the star comes on, hundreds of lights pop on and twinkle, gifts drop under the tree and snow falls. The camera keeps circling the tree.

Made by **[zenyxsa](https://github.com/zenyxsa)**.

**Live demo:** https://zenyxsa.github.io/christmas-tree/

## Run it
You need **Node.js** (https://nodejs.org).

```bash
cd christmas-tree
npm start
```

Open **http://localhost:5173** in Chrome. Drag to look around, scroll to zoom, and press **🎄 Write it again** to watch it being written again.

No Node.js? In VS Code, install the **Live Server** extension, right-click `index.html` and choose *Open with Live Server*.

## Make it yours
- Add languages: put more phrases in the `WORDS` list.
- A taller or wider tree: change `TREE_HEIGHT` and `TREE_RADIUS`.
- More branches: raise `LEVELS`.
- Slower or faster writing: change `BUILD_TIME`.
- Light colours: edit the `COLOURS` list. More lights: raise `NB`.
- Put a name or a message in `WORDS` and the whole tree is written with it.
