# 🛡️ IDS Evasion Lab

> Un détecteur d'intrusion par apprentissage automatique peut-il être trompé par
> un attaquant qui se contente de **remplir ses paquets** et de **ralentir son trafic** ?
> Oui. Ce projet le mesure, puis tente de le corriger.

![Python](https://img.shields.io/badge/python-3.11-blue)
![Jeu de données](https://img.shields.io/badge/données-CIC--IDS2017%20(CNS2022)-orange)
![Modèles](https://img.shields.io/badge/modèles-LogReg%20·%20RF%20·%20XGBoost-purple)
![Tests](https://img.shields.io/badge/tests-30%20unittest-brightgreen)

---

## En bref

| Question | Réponse courte |
|---|---|
| Les détecteurs sont-ils bons sur des attaques connues ? | Oui : F1 de 0,987 à 0,996 sur 226 157 flux de test. |
| Un attaquant boîte noire peut-il les contourner ? | Oui. Le rappel de la régression logistique chute de 0,818 à 0,490. |
| L'entraînement adverse aide-t-il ? | Oui contre l'attaque connue : le rappel revient presque au niveau propre. |
| Et face à des familles d'attaque jamais vues ? | Non. Rappel de 0,27 à 0,69 le vendredi, et XGBoost durci reste évadé à 98,7 % sur DDoS. |

Le **rapport complet** est le notebook
[`notebooks/02_final_report.ipynb`](notebooks/02_final_report.ipynb). Il relit les
résultats agrégés de `results/final/` et s'exécute en quelques secondes.

---

## Le jeu du chat et de la souris

Le projet se joue en deux rôles, tenus successivement par la même personne.

### 🎯 Côté défenseur
- Trois détecteurs entraînés sur les flux réseau : régression logistique, forêt aléatoire, XGBoost.
- Découpage **temporel par strate**, prétraitement sans fuite, réglage uniquement sur la validation.

### 🕵️ Côté attaquant
- Boîte noire à score : l'attaquant interroge le modèle, sans connaître ses paramètres ni ses données.
- Deux leviers réalistes seulement, côté client (`Fwd`) : **remplissage** des paquets et **délai** entre paquets.
- Chaque flux modifié doit rester cohérent (bornes, relations durée / paquets / octets / débits).
- Recherche aléatoire bornée, puis recherche par grille et attaque multi-détecteurs.

### 🔧 Riposte
- **Entraînement adverse** : on réentraîne chaque détecteur avec des copies d'attaques perturbées.
- Contrôle que les flux normaux perturbés ne déclenchent pas de fausses alertes en masse.

---

## Résultats (segment test, une seule exécution)

Rappel avant → après l'attaque par grille (amplitude A = 2), sur au plus 300 attaques par famille :

| Détecteur | Sans défense | Avec entraînement adverse |
|---|---|---|
| Régression logistique | 0,818 → **0,490** | 0,832 → 0,813 |
| Forêt aléatoire | 0,836 → **0,675** | 0,845 → 0,844 |
| XGBoost | 0,919 → **0,866** | 0,927 → 0,926 |

<p align="center">
  <img src="results/final/test_recall_vs_amplitude.png" alt="Rappel selon l'amplitude de la perturbation" width="80%">
</p>

**Leçon principale.** Le durcissement protège contre l'attaque qu'on lui a montrée,
pas contre l'inconnu. Sur le vendredi (Portscan, DDoS, Botnet, absents de
l'entraînement), le score « par strate » s'effondre : c'est une borne optimiste.

Les courbes précision-rappel sont dans `results/final/test_pr_curves.png`, et toutes
les métriques par famille dans les CSV de `results/final/`.

---

## Lancer le projet

### 1. Environnement

```bash
python3.11 -m venv .venv
source .venv/bin/activate              # Windows : .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt        # versions épinglées
pip install -r requirements-dev.txt    # ruff, jupyter (pour le notebook)
```

### 2. Données (non incluses dans le dépôt)

Téléchargez la version corrigée de CIC-IDS2017 publiée par l'équipe CNS2022
([page officielle](https://intrusion-detection.distrinet-research.be/CNS2022/CICIDS2017.html)) :

```text
https://intrusion-detection.distrinet-research.be/CNS2022/Datasets/CICIDS2017_improved.zip
taille attendue : 343 549 013 octets
```

Décompressez-la pour obtenir `monday.csv` … `friday.csv` dans
`data/raw/CICIDS2017_improved/`. Ces fichiers sont ignorés par Git.

### 3. Pipeline

```bash
python -m unittest discover -s tests                       # 30 tests
python -m src.data.audit_dataset                           # audit du jeu
python -m src.defenses.adversarial_training                # durcissement (validation)
python -m src.evaluation.final_evaluation --segment test   # ~15 min, une seule fois
python -m src.evaluation.final_evaluation --segment friday # après le test
python -m src.evaluation.make_figures --segment test
```

L'évaluation finale reconstruit les six modèles, vérifie qu'ils reproduisent
exactement la validation, puis **refuse de tourner deux fois** sur un même segment.
Pour un essai de reproduction, supprimez `results/final/<segment>_clean.csv`.

Graines : 42 (modèles et copies adverses), 1234 (attaque d'évaluation), 99 (flux normaux perturbés).

---

## Carte du dépôt

| Dossier | Rôle |
|---|---|
| `src/data/` | chargement, audit, prétraitement, découpage temporel |
| `src/models/` | baselines, réglage, profils des détecteurs |
| `src/attacks/` | perturbations réalistes, recherche aléatoire, grille, multi-cibles |
| `src/defenses/` | entraînement adverse, contrôle des flux normaux |
| `src/evaluation/` | évaluation finale et figures |
| `docs/` | modèle de menace, protocoles et rapport de chaque expérience |
| `notebooks/` | audit du jeu (01) et rapport final (02) |
| `results/final/` | métriques agrégées et figures, sans donnée brute |
| `tests/` | tests unitaires |

## Transparence méthodologique

- Le test et le vendredi n'ont servi qu'une fois, à l'évaluation finale.
- Les spécifications du durcissement et de l'évaluation finale ont été écrites avant leur exécution.
- Choix faits après coup, et déclarés comme tels : le découpage par strate,
  l'enregistrement de la spécification d'attaque v1, l'attaque de la régression
  logistique et de la forêt, et le durcissement des trois modèles
  (détails dans `docs/PROJECT_HANDOFF.md`, section 10).

## Limites

- Attaquant non adaptatif : il ne connaît pas la défense.
- Seulement deux perturbations (remplissage et délai côté client).
- Modifications sur les caractéristiques de flux, pas sur de vrais paquets.
- Une seule graine d'entraînement.

## Cadre

Projet académique (module « Machine Learning pour la cybersécurité »). Données
publiques uniquement : aucune attaque n'a visé un système réel.
