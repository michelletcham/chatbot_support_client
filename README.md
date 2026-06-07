# Chatbot Support Client

Un projet de chatbot de support client développé en Python, utilisant le modèle **LLaMA 3** via l'API **Groq** et une interface web **Gradio**.

---

## Description

Ce projet vise à montrer comment spécialiser un modèle pré-entraîné sans fine-tuning, en utilisant le few-shot prompting et un dataset réel de support client. L'utilisateur peut sélectionner une catégorie de problème, un type de profil client, et comparer les réponses avec ou sans few-shot.

---

## Cas d'application

- **Agent conversationnel / chatbot de support client**
- Domaine : support client réel
- Objectif : améliorer la qualité des réponses via le prompt engineering et le few-shot

---

## Données utilisées

- Dataset Hugging Face : `bitext/Bitext-customer-support-llm-chatbot-training-dataset`
- Exploration des données : distribution des catégories, longueurs des textes, statistiques générales
- Nettoyage : suppression des doublons, valeurs manquantes et textes trop courts

---

## Fonctionnalités

- Sélection de la **catégorie de support**
- Sélection du **type de profil client**
- Activation/désactivation du **few-shot prompting**
- Contrôle de la **longueur de la réponse** (`max_tokens`)
- Contrôle de la **créativité** (`temperature`)
- Interface de chat interactive avec **Gradio**

---

## Évaluation

- Comparaison **zero-shot vs few-shot**
- Métriques utilisées : **ROUGE-1**, **ROUGE-2**, **ROUGE-L** et **similarité cosinus TF-IDF**
- Résultats analysés et interprétés pour mesurer l'impact du few-shot prompting

---

## Limites et perspectives

- Le projet utilise des techniques de prompt engineering plutôt que du fine-tuning, ce qui limite la spécialisation mais reste adapté pour un prototype rapide.
- L'évaluation est basée sur des métriques automatiques qui mesurent la similarité textuelle ; une validation humaine serait utile pour juger l'empathie et la qualité réelle des réponses.
- En perspective, il serait possible d'ajouter une approche RAG, un filtrage plus fin des exemples few-shot, ou un vrai fine-tuning sur des données client spécifiques.

---

## Stack technique

- **Modèle** : LLaMA 3 (`llama3-8b-instant`) via API Groq
- **Interface** : Gradio (`gr.ChatInterface`)
- **Dataset** : Hugging Face
- **Langage** : Python 3

---

## Installation & Lancement

### 1. Cloner le projet

```bash
git clone <url-du-repo>
cd <nom-du-dossier>
```

### 2. Installer les dépendances

```bash
pip install -r requirements.txt
```

### 3. Configurer la clé API Groq

Créer un fichier `.env` à la racine avec :

```bash
KEY=votre_cle_api_groq
```

### 4. Lancer le notebook

Ouvrir `chatbot_support_client.ipynb` dans Jupyter ou VS Code Notebook et exécuter les cellules dans l'ordre.

La dernière cellule lance l'interface Gradio et ouvre un lien web interactif.

---

## Structure du projet

```
projet-final-michelle/
├── chatbot_support_client.ipynb   # Notebook principal
├── requirements.txt               # Dépendances Python
└── README.md                      # Ce fichier
```

---

## Auteurs

Projet réalisé dans le cadre du cours Large Language Models.

- Michelle

