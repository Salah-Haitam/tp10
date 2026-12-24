# Fiche du modèle : MaintAI, prédiction de panne

Version : 1.0.0 · Date : 24/12/2026 · Équipe : Haitam Salah-Eddine (compléter avec les membres du groupe)

## Ce que fait le modèle
Le modèle reçoit un relevé de quatre capteurs et rend une probabilité de panne entre 0 et 1. Si elle atteint le seuil, MaintAI affiche une alerte. Le modèle ne décide de rien d'autre : c'est le chef d'équipe qui choisit de contrôler la machine ou non.

Type : régression logistique (scikit-learn 1.8.0, C = 1,0) sur des variables standardisées.

## Données
- Origine : **données synthétiques**, générées par `maintai/dataset.py` (graine 42). Aucune machine réelle n'a été mesurée.
- Taille : 5 000 relevés ; 4 000 pour l'entraînement, 1 000 pour le test, avec la même part de pannes dans les deux (découpage stratifié).
- Cible : `failure` (1 = panne), 13,6 % des relevés.

| Variable | Unité | Plage dans les données |
|---|---|---|
| `temperature_c` | °C | 23,5 à 94,5 |
| `vibration_mm_s` | mm/s | 0,02 à 22,23 |
| `load_pct` | % de la charge nominale | 20 à 100 |
| `runtime_hours` | heures | 3 à 20 000 |

## Performances
Sur les 1 000 relevés de test, dont 136 pannes :

| | MaintAI au seuil 0,15 | « Jamais de panne » |
|---|---|---|
| Rappel | 0,875 (119 pannes vues sur 136) | 0 |
| Précision | 0,500 (119 vraies pannes sur 238 alertes) | sans objet (aucune alerte) |
| F1 | 0,636 | 0 |
| Exactitude | 0,864 | 0,864 |
| Coût | 348 500 DH | 1 360 000 DH |

L'exactitude est la même dans les deux cas : elle ne permet pas de juger ce modèle. Sans seuil : AUC = 0,944 et AP = 0,760.

## Seuil d'alerte
Seuil utilisé : 0,15

Il a été choisi par le coût (ADR 009) : 10 000 DH pour une panne ratée, 1 500 DH pour une fausse alerte. Sur 1 000 relevés, il donne 238 alertes, dont 119 fausses, et laisse passer 17 pannes, soit 348 500 DH. Le seuil précédent, 0,30, coûtait 433 000 DH. Si ces deux prix changent, le seuil est à recalculer.

## Ce qui compte pour le modèle

| Rang | Variable | Coefficient | Permutation (baisse de l'AP) |
|---|---|---|---|
| 1 | `vibration_mm_s` | 2,164 | 0,519 |
| 2 | `temperature_c` | 1,370 | 0,171 |
| 3 | `load_pct` | 1,248 | 0,162 |
| 4 | `runtime_hours` | 0,718 | 0,055 |

Pour une alerte précise, `POST /v1/explain` donne la part de chaque variable dans le résultat. Cette explication décrit le calcul du modèle, pas la cause physique de la panne.

## Limites
- **Données synthétiques** : les performances sur de vraies machines sont inconnues. Il faut réentraîner et remesurer avec des relevés réels.
- **Variables absentes** : le modèle ne connaît ni le type de machine, ni la date du dernier entretien, ni la pression, ni le bruit.
- **Un relevé isolé** : il ne voit pas l'évolution. Une vibration qui double en une semaine lui échappe si la valeur reste moyenne.
- **Hors des plages d'entraînement** : l'API accepte jusqu'à 150 °C, 50 mm/s et 100 000 h, mais le modèle n'a rien vu au-delà du tableau ci-dessus. Dans ces zones, il extrapole.
- **Seuil choisi sur le jeu de test** : les chiffres au seuil 0,15 sont donc un peu optimistes. Un jeu de validation séparé serait plus rigoureux.
- **17 pannes ratées pour 1 000 relevés** : l'absence d'alerte ne prouve pas que la machine est saine.
- **`/v1/explain` ne marche qu'avec la régression logistique**, pas avec `--model forest`.

## Usage prévu
**Fait pour** : aider l'atelier à choisir quelles machines contrôler en premier.

**Pas fait pour** : arrêter une machine automatiquement, remplacer les contrôles de sécurité ou l'entretien prévu, juger le travail d'un technicien, ou être utilisé sur une autre machine sans nouvelles mesures.
