# Autonomous Driving Car

## Environnement

```bash
python3 -m venv .env
source .env/bin/activate
pip install -r requirements.txt
```

Dans VS Code / Jupyter, choisir le kernel `.env/bin/python`.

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
