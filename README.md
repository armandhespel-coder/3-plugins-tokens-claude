# 3 plugins gratuits pour économiser tes tokens Claude

Les 3 outils de la vidéo, avec l'installation. Utile surtout dans **Claude Code** (c'est là que Claude lance des commandes et relit tes fichiers).

## 1. RTK : jusqu'à 90 % de bruit en moins dans ce que tes commandes renvoient
https://github.com/rtk-ai/rtk
```
curl -fsSL https://raw.githubusercontent.com/rtk-ai/rtk/refs/heads/master/install.sh | sh
rtk init -g
```
Mac : `brew install rtk` puis `rtk init -g`. `rtk gain` te montre les tokens économisés.

## 2. Graphify : une carte de ton projet, Claude va direct dans la bonne pièce
https://github.com/Graphify-Labs/graphify
```
uv tool install graphifyy
graphify install
```
Puis dans Claude Code : `/graphify .`

## 3. UI UX Pro Max : les règles d'un vrai designer pour Claude
https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
```
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

---
Par [@hespel_armand](https://www.instagram.com/hespel_armand/)
