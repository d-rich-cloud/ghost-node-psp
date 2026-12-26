# ghost-node-psp

A small Flask page ("GHOST-NODE HUD") meant to be shown in the browser of an old PSP, served by a Raspberry Pi on a separate lab network.

The page is a static display. The Nmap and AI buttons only show a placeholder alert, and they are not connected to a scanner or a model. The page has no login and listens on port 5000, so keep it on an isolated lab network.

The full write-up, including the security notes and a suggested login, is in the home-lab repository: [home-lab/ghost-node-psp](https://github.com/d-rich-cloud/home-lab/tree/main/ghost-node-psp).

## Run

```bash
pip install flask
python3 ghost_node.py
```
