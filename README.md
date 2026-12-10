# Autonomous Driving Car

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

1. Télécharger l'archive `raw.zip` depuis : <LIEN_DU_PARTAGE>
2. La décompresser à la racine du projet pour obtenir :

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

Les entraînements présents dans ces CSV sont sautés, seul le premier CNN (`model1`) est réentraîné. Pour refaire une comparaison depuis zéro, supprimer le CSV correspondant. Les poids des autres réseaux ne sont pas dans Git.
