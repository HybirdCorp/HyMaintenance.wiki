# Pré-requis

Voici la liste des logiciels que vous devez installer avant de commencer l'installation de HyMaintenance.
Installez python3 :
```
sudo apt-get install python3
```
Installez virtualenv :
```
sudo apt-get install python3-pip
pip3 install virtualenv
```
Installez virtualenvwrapper :
```
sudo apt-get install virtualenvwrapper
```
Installez git :
```
sudo apt-get install git
``` 

# Installation
Voici la procédure à suivre pour installer HyMaintenance.
Clonez le dépôt git :
```
git clone https://github.com/HybirdCorp/HyMaintenance.git
```
Créez un environnement virtuel :
```
cd HyMaintenance
mkvirtualenv <nom_venv>
```
Activer votre environnement virtuel :
```
workon <nom_venv>
```
Installez toutes les librairies pythons nécessaires (cf requierements.txt) :
```
pip install coverage==4.0.3
pip install django-debug-toolbar==1.4
pip install django-extensions==1.6.7
pip install django-grappelli==2.10.1
pip install django-ordered-model==1.2.1
pip install django>=1.11.0
pip install factory_boy==2.8.1
pip install flake8==3.2.1
pip install ipython==5.1.0
pip install isort==4.2.5
pip install psycopg2==2.6.2
pip install python-crontab==2.1.1
pip install python-dateutil==2.6.0
pip install pytz==2016.4
pip install raven==5.32.0
pip install tox==2.3.1
```

# Utilisation
Pour lancer HyMaintenance, mettez-vous dans le dossier hymaintenance :
```
cd hymaintenance
```
Lancez la commande :
```
python manage.py runerver
```
Si vous n'avez pas PostgreSQL d'installer, lancez le serveur à l'aide cette commande :
```
python manage.py runerver --settings=hymaintenance.sqlite_tests_settings
```

# Développement avec PyCharm
Voici la procédure pour ouvrir le projet HyMaintenance avec PyCharm.
Installez PyCharm :
```
sudo add-apt-repository ppa:viktor-krivak/pycharm
sudo apt-get update; sudo apt-get install pycharm
```
Ouvrir un projet existant en cliquand sur le dossier HyMaintenance

Configurez PyCharm pour qu'il utilise votre environnement virtuel dans *file/Settings .../Project: hymaintenance/Project Interpreter* et mettez le chemin de votre environnement virtuel.
Vérifiez qu'il y a bien écrit dans *Project Interpreter* 
`Python 3.6 (<nom_venv>) ~/.virtualenvs/venv/bin/python`

Dites à PyCharm que le code source se trouve dans *HyMaintenance/hymaintenance* en cliquand sur le dossier puis sur *Mark as Souces*
