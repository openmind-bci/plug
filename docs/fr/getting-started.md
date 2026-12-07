# Premiers pas sans casque EEG (5 minutes)

[English](../getting-started.md) | **Français**

Ce guide diffuse sur votre machine un EEG synthétique réaliste, le vérifie, puis
observe en direct l'effet d'imagerie motrice. Aucun matériel, aucun téléchargement.

## 1. Installer (1 min)

```bash
git clone https://github.com/openmind-bci/plug.git
cd plug
uv sync                     # or: pip install openmind-plug
uv run openmind-plug --version
```

## 2. Diffuser un EEG synthétique (1 min)

```bash
uv run openmind-plug stream --source synthetic --montage C
```

Vous publiez désormais `openmind-eeg` : 8 canaux (FC3, FC4, C3, Cz, C4, CP3, CP4, CPz)
à 250 Hz, en microvolts, plus un flux `openmind-markers`. Laissez-le tourner.
(D'autres programmes, comme les scènes de calibration d'OpenMind Sandbox, peuvent
aussi publier des flux `openmind-markers` : les consommateurs les lisent tous et les
fusionnent.) Dans ce terminal, des touches simples changent ce que fait
l'utilisateur simulé :

| Touche | Effet |
|---|---|
| `a` / `d` | imagine la main **gauche** / **droite** : le rythme mu chute sur C4 / C3 |
| `s` | imagine les **pieds** : chute sur Cz |
| `r` | retour au **repos** |
| `e` | ferme / ouvre les yeux : l'alpha monte à l'arrière de la tête |
| `b` | clignement : grande onde lente sur Fp1 (montages `A` ou `B` uniquement : le montage `C` n'a pas de Fp1, le clignement est donc presque invisible) |
| `j` | double serrement des mâchoires : deux courtes bouffées musculaires sur chaque électrode |
| `q` | quitter |

## 3. Vérifier le flux (1 min)

Dans un second terminal :

```bash
uv run openmind-plug check-stream      # metadata, rate, timestamps: should print OK
uv run openmind-plug quality           # every channel should be "good"
```

## 4. Voir l'effet (2 min)

```bash
uv run python examples/print_band_power.py
```

Chaque ligne affiche la puissance de la bande mu sur C3 et C4. Appuyez sur `a`
dans le premier terminal : après une fraction de seconde, la barre **C4**
rétrécit (désynchronisation sur l'hémisphère opposé à la main imaginée). Appuyez
sur `r`, puis sur `d` : cette fois, c'est **C3** qui rétrécit. Pour des traces
défilantes à la place :

```bash
uv run python examples/plot_live.py
```

## Prochaines étapes

- Rejouer de l'EEG réel issu d'un jeu de données public :
  `uv sync --extra replay`, puis
  `uv run openmind-plug stream --source replay --dataset physionetmi --montage A`.
- Enregistrer une session : `uv run openmind-plug record --subject P01 --duration 60`
  ([enregistrement](../recording.md)).
- Alimenter n'importe quel consommateur LSL : OpenMind Core, LabRecorder, MNE-LSL.
  Le format du flux est décrit dans la
  [spécification](../stream-spec.md).
- Session de calibration scriptée : `uv run python examples/stream_synthetic.py`.
