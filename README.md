# 🐉 Dragon's Ante

**Mini-jeu de poker roguelite fantasy pour Foundry VTT.** Construisez des combinaisons, exploitez vos Atouts, multipliez votre score et accumulez des pièces d'or. Projet en développement actif.

[![Release](https://img.shields.io/github/v/release/Saurusius/dragons-ante?display_name=tag&style=flat-square)](https://github.com/Saurusius/dragons-ante/releases/latest) ![Foundry VTT](https://img.shields.io/badge/Foundry%20VTT-14-7b2d2d?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-ES%20modules-333333?style=flat-square&logo=javascript) ![CSS](https://img.shields.io/badge/CSS-UI-333333?style=flat-square&logo=css3) ![Licence MIT](https://img.shields.io/badge/Licence-MIT-2f855a?style=flat-square)

## Installation et mises à jour

### Depuis Foundry VTT (recommandé)

1. Dans **Configuration et installation**, ouvrez **Modules complémentaires → Installer un module**.
2. Collez l'URL du manifeste :

```text
https://github.com/Saurusius/dragons-ante/releases/latest/download/module.json
```

3. Installez le module, puis activez **Dragon's Ante** dans votre monde.

Ce manifeste permet à Foundry de détecter les mises à jour des versions publiées.

### Installation manuelle

Téléchargez `dragons-ante-vX.Y.Z.zip` depuis la [dernière release](https://github.com/Saurusius/dragons-ante/releases/latest). Extrayez son contenu dans `FoundryVTT/Data/modules/dragons-ante/`, avec `module.json` directement dans ce dossier. Relancez Foundry et activez le module.

## Fonctionnalités

- Interface de jeu plein écran repensée autour d’un cockpit de score très lisible
- Système de mains, combinaisons et multiplicateurs de score
- **Atouts** aux effets variés et aux raretés distinctes
- Atouts inspirés de personnages, créatures et archétypes de Pathfinder
- Économie en **pièces d'or**
- Chroniques du Dragon et suivi persistant des performances
- Sauvegarde atomique de la run et des Chroniques
- Raccourcis clavier en jeu : 1–8, Entrée, D et Échap
- Effets visuels, animations et confettis
- Ambiance sonore et effets audio
- Interface pensée pour être jouée directement depuis une partie Foundry
- Support de plusieurs raretés d'Atouts

Dragon's Ante est encore en évolution : de nouveaux Atouts, mécaniques et raffinements d'interface viendront enrichir le module au fil des versions.

## Utilisation

Une fois le module activé, Dragon's Ante ajoute son interface de jeu directement dans Foundry VTT.

L'objectif est simple : exploiter les cartes distribuées, construire des combinaisons efficaces et utiliser les Atouts au bon moment pour pousser le score toujours plus haut.

Certaines mécaniques, valeurs et interfaces peuvent encore évoluer pendant la phase de développement.

## Version actuelle — 0.6.1

- Lisibilité des choix de boosters : titres, catégories et descriptions ne doivent plus se chevaucher.
- Typographie fonctionnelle harmonisée et police fantasy réservée aux grands titres.

## Compatibilité et technologies

| Élément | Information |
| --- | --- |
| Version publiée | `0.6.1` |
| Foundry VTT minimum | 14 |
| Version vérifiée (manifeste) | 14 |
| Langues déclarées | Français, English |
| Technologies | JavaScript (ES modules), CSS, JSON, API Foundry VTT |
| Identifiant du module | `dragons-ante` |

## Développement et contribution

```bash
git clone https://github.com/Saurusius/dragons-ante.git
cd dragons-ante
git switch dev
npm test
```

`dev` est la branche de développement ; `master` est réservée aux versions stables. Proposez vos contributions via une pull request vers `dev`. Les workflows GitHub Actions contrôlent le manifeste et la syntaxe du module, ainsi que les tests lorsqu'ils existent. La promotion d'une version et sa publication restent des opérations distinctes.

[Signaler un problème ou proposer une amélioration](https://github.com/Saurusius/dragons-ante/issues).

Utilisez une version récente de Node.js pour exécuter les tests locaux.

## Documentation

- [Structure du module](STRUCTURE.md)
- [Journal des modifications](CHANGELOG.md)
- [Releases publiées](https://github.com/Saurusius/dragons-ante/releases)

## Licence et crédits

Le code et les contenus originaux dont Saurusius détient les droits sont distribués sous [licence MIT](LICENSE). Cette licence ne s'étend pas aux marques, univers, œuvres ni autres contenus de tiers, qui restent soumis à leurs conditions de réutilisation respectives.

Dragon's Ante est un projet communautaire non officiel conçu pour Foundry Virtual Tabletop.

Les références à **Pathfinder** et à son univers appartiennent à leurs ayants droit respectifs.  
**Foundry Virtual Tabletop** est une marque de Foundry Gaming LLC.

Ce projet n'est ni affilié ni officiellement approuvé par Paizo Inc. ou Foundry Gaming LLC.
