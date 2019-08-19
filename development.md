# Développement

## Prérequis

- Python 3.6 +

Optionnels :

- Pipenv (recommandé)

## Environnement

Dans un terminal :

```powershell
pipenv install --dev
```

## En cas de problème avec Pipenv (Léo)

* Création de l'environnement virtuel via virtualenv : 

```powershell
python -m venv .virtualenv
.virtualenv\Scripts\activate.bat
```

* Installation des dépendances :

```powershell
pip install -r requirements.txt
pip install -r requirements_dev.txt
```

