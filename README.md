# Autonomous Driving Car

Charles de Pluvié et Mathys Vermeulen, ENIB, projet du module d'IA (décembre 2026).

On choisit l'action d'une petite voiture (forward, backward, left, right) à partir de l'image de sa caméra, en imitant les décisions d'un pilote. Tout le travail est dans `main.ipynb` : le code en anglais, les analyses en français, sous chaque résultat.

## Ce qu'on a fait

- **Exploration** : 25 227 images sur 3 sessions, dont 97 % dans session_01. Chaque image est alignée avec la dernière action envoyée par le pilote (`merge_asof`). Les actions sont très déséquilibrées : 55 % de left, 0.5 % de right. `stop` est retiré, car rien ne le distingue sur l'image.
- **Split dans l'ordre du temps** : 70 / 15 / 15 % de session_01, avec 5 s retirées autour des frontières. session_02 et session_03 servent de test sur un autre jour. test ne sert à aucun choix.
- **Prétraitement** : flip horizontal (left ↔ right), changements de couleurs (±30 %), poids des classes en racine carrée. Images gardées en 112×112, en uint8, sur le GPU.
- **Fréquences et délais** : 4 fréquences (toutes les images, 10, 5, 2 Hz) × 5 délais (−200 à +200 ms), 2 seeds chacun, soit 40 entraînements du même CNN. Un délai de 0 à +200 ms et 5 Hz ou plus donnent le meilleur macro F1. On garde +100 ms et toutes les images.
- **Modèles** : un CNN à nous (131 684 paramètres), puis ResNet18, MobileNetV3 et EfficientNet-B0 pré-entraînés sur ImageNet, figés ou fine-tunés. Le fine-tuning gagne : 0.77 à 0.79 de macro F1 sur val, contre 0.69 pour notre CNN.
- **Évaluation** : macro F1, matrices de confusion et temps de prédiction sur CPU. Score final de ResNet18 fine-tuné : macro F1 de 0.76 sur test et 0.79 sur l'autre jour (images retournées comprises).

## Ajouts et variantes

- Évaluation aussi sur les images retournées, car il n'y a que 19 vrais virages à droite dans test.
- 2e test sur un autre jour, pour voir si le modèle généralise.
- Entraînement compté en batchs, avec une évaluation tous les 100 batchs, pour comparer les fréquences de façon juste.
- Pas de régression de la vitesse ni de classes forward_low / medium / high : forward_high n'a aucune image, et la vitesse ne se voit pas sur l'image (le détail est dans le notebook).

## Avec plus de temps

- **Vitesse** : réenregistrer des sessions à plusieurs vitesses sur le même circuit, puis ajouter les classes de vitesse.
- **Mesurer chaque prétraitement** : refaire l'entraînement sans flip, sans couleurs, puis sans poids des classes, avec 2 seeds chacun.
- **Données synthétiques** (mixup) pour backward, à comparer au flip et aux poids des classes.
- **Plusieurs images à la suite** : les 3 à 5 dernières images empilées en entrée du CNN, ou un ConvLSTM, pour voir le mouvement.
- **Images en 224×224** : on les a réduites en 112×112 pour aller plus vite, sans comparer. Réentraîner ResNet18 fine-tuné en 224×224 (3.8 Go en uint8), avec 2 seeds, et comparer le macro F1 sur val.
- **Déploiement** (on n'a pas eu l'occasion de le tester sur la voiture) : exporter le modèle en TorchScript ou ONNX, mesurer le temps de prédiction sur le Raspberry Pi, puis choisir entre ResNet18 et notre CNN.

## Comment on a travaillé

- On a surtout avancé ensemble : on décidait à deux ce qu'on voulait faire et pourquoi, puis l'un ou l'autre passait à l'implémentation.
- L'auteur d'un commit dit surtout sur quelle machine on travaillait à ce moment-là (le Mac ou le PC avec la carte NVIDIA), pas qui a fait le travail.

## Utilisation de l'IA

- On a d'abord réfléchi nous-mêmes à ce qu'on voulait obtenir et comment. Notre but était d'avoir le rôle de concepteurs : bien comprendre les données et le problème, et faire les choix.
- Une grande partie de l'implémentation a été faite avec l'IA. Elle nous a permis d'avancer plus vite et de faire des choses plus performantes, en prenant en charge le code fastidieux, où il faut connaître chaque fonction et chaque mot-clé.
- C'était la première fois qu'on faisait un projet de ce type et on se posait beaucoup de questions : on s'en est aussi servi pour remettre nos choix en question et pour nous expliquer certains concepts. On ne prenait pas ses réponses pour acquises, mais elle nous a aidés à faire des choix bien plus réfléchis.
- Pour la présentation et la rédaction (ce README, les analyses du notebook), l'IA a proposé la structure et une première version, qu'on a relues et validées selon ce qu'on voulait montrer.

## Configuration

Python 3.12 / 3.13, PyTorch 2.14.1 et torchvision 0.29.1, pandas, numpy, scikit-learn, matplotlib, Pillow (voir `requirements.txt`). Utilisé sur un Mac M1 (mps) et sur Windows avec une carte NVIDIA (cuda, run complet du notebook). Le code choisit cuda, mps ou cpu tout seul. Les poids ImageNet des réseaux pré-entraînés sont téléchargés par torchvision au premier lancement.

## Environnement

Mac / Linux :

```bash
python3 -m venv .env
source .env/bin/activate
pip install -r requirements.txt
```

Windows (PowerShell) :

```powershell
python -m venv .env
.env\Scripts\Activate.ps1
pip install -r requirements.txt
```

Dans VS Code / Jupyter, choisir le kernel `.env/bin/python` (Windows : `.env\Scripts\python.exe`).

## Données

Le dataset n'est **pas** dans Git (≈ 2 Go). Pour l'obtenir :

Décompresser l'archive `raw.zip` fournie par le professeur à la racine du projet, pour obtenir :

```
raw/
├── session_01/
│   ├── Images/
│   └── labels.csv
├── session_02/
└── session_03/
```

`labels.csv` est séparé par des `;` :
`time_in_ms;speedA;speedB;GPIO1;GPIO2;GPIO3;GPIO4`

## Lancer le notebook

Une fois `raw/` en place, exécuter `main.ipynb` en entier, dans l'ordre. Le dossier `processed/` (index et images réduites) est créé automatiquement, le premier chargement des images prend 1 à 2 min.

Le dossier `models/` contient déjà :

- `dataset_comparison.csv` : résultats des 40 entraînements délai × fréquence
- `pretrained_comparison.csv` : résultats des 12 entraînements des CNN pré-entraînés
- `resnet18_finetune_s0.pt` : poids du meilleur réseau, utilisés pour le score final sur test

Les entraînements présents dans ces CSV sont sautés, seul le premier CNN (`model1`) est réentraîné. Pour refaire une comparaison depuis zéro, supprimer le CSV correspondant. Les poids des autres réseaux ne sont pas dans Git. Comme model1 est réentraîné, ses chiffres peuvent être un peu différents de ceux commentés dans le notebook.

Le dossier `presentation/` contient les figures (`figures/`) et les tableaux (`tables/`) du notebook, ainsi que ses sorties texte (`resultats.md`), copiés depuis ses sorties enregistrées. Les slides de la soutenance sont dans `presentation.pdf`.
