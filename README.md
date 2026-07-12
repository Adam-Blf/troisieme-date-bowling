# 🐀🎳 Un troisième date bowling ?

<!-- adam-badges:start -->
[![commits](https://img.shields.io/github/commit-activity/t/Adam-Blf/troisieme-date-bowling?color=001329&label=commits&style=flat-square)](https://github.com/Adam-Blf/troisieme-date-bowling/commits)
[![visites](https://hits.sh/github.com/Adam-Blf/troisieme-date-bowling.svg?style=flat-square&label=visites&color=001329)](https://hits.sh/github.com/Adam-Blf/troisieme-date-bowling/)
[![last commit](https://img.shields.io/github/last-commit/Adam-Blf/troisieme-date-bowling?color=D4A437&style=flat-square&label=dernier%20push)](https://github.com/Adam-Blf/troisieme-date-bowling/commits)
[![top language](https://img.shields.io/github/languages/top/Adam-Blf/troisieme-date-bowling?style=flat-square)](https://github.com/Adam-Blf/troisieme-date-bowling)
[![license](https://img.shields.io/github/license/Adam-Blf/troisieme-date-bowling?style=flat-square&color=D4A437)](LICENSE)
<!-- adam-badges:end -->

Mini-site one-page pour poser **une** question. Direction artistique **Ratatouille** -
bistro parisien, ciel de Paris la nuit, guirlandes chaudes, nappe à carreaux,
palette cuivre / rouge tomate / crème parchemin.

## Comment ça marche

1. **Porte d'entrée** - il faut entrer les deux bonnes dates de naissance
   pour passer en cuisine (sinon Rémy te recale).
2. **La question** - « Veux-tu venir à un troisième date bowling avec moi ? »
   - Le bouton **Non** s'enfuit à chaque survol / clic et change de message.
   - Le bouton **Oui** grossit à chaque « non » esquivé.
3. **La chute** - le « Oui » déclenche un message surpris (« Oh, vraiment ?! »)
   + confettis aux couleurs du bistro. Le ton s'adapte au nombre de « non ».

## Architecture

```mermaid
flowchart TD
    GATE["Porte d'entree<br/>gate des deux dates de naissance"]
    Q["La question<br/>troisieme date bowling ?"]
    NON["Bouton Non<br/>fuit + change de message"]
    OUI["Bouton Oui<br/>grossit a chaque non esquive"]
    FIN["La chute<br/>message surpris + confettis canvas"]
    GATE -- dates correctes --> Q
    GATE -- erreur --> GATE
    Q --> NON --> Q
    Q --> OUI --> FIN
```


## Stack

- Un seul fichier `index.html` - HTML + CSS + JS vanilla, zéro dépendance.
- Confettis sur `<canvas>`, skyline Eiffel en SVG inline, fonts Google
  (Playfair Display + Caveat + Plus Jakarta Sans).

## Lancer

Ouvrir `index.html` dans un navigateur. C'est tout.

## Déployer

```bash
npx vercel --prod
```

Hébergement statique pur, déployable partout (Vercel, Netlify, GitHub Pages).
