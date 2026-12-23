# picto-fiche-societe

Pictogrammes Inneance hébergés pour les courriels Outlook (fiches société et autres pages collées dans un courriel).

## Pourquoi ce dépôt

Quand une page HTML est copiée depuis le navigateur puis collée dans Outlook, les images intégrées au fichier sont reconverties et leur transparence est remplacée par du blanc : carrés blancs sur les fonds rosés, carrés clairs en mode sombre. Une image appelée par son adresse web n'est pas reconvertie : Outlook affiche le PNG d'origine, transparence comprise (test validé le 19/12/2026, copier-coller depuis Brave dans le nouvel Outlook).

Ce dépôt doit rester **public** : une image d'un dépôt privé ne s'affiche pas chez les destinataires.

## Contenu

`png/` : les 28 pictogrammes de la charte Inneance (jeu Lucide, trait 2), en rouge #e51d32, fond transparent, 52 × 52 px (affichage à 26 × 26 px).

| Usage dans la fiche société | Fichier |
|---|---|
| Préambule | building.png |
| Éléments financiers | chart.png |
| Éléments techniques | lightbulb.png |
| Profils techniques, effectif | users.png |
| Organigramme opérationnel | workflow.png |
| Organigramme, nombre d'entités | network.png |
| Chiffre d'affaires | banknote.png |
| Salaires | wallet.png |
| Profils techniques (bandeau) | cpu.png |

Variante blanche (#ffffff), même format, à poser uniquement sur un aplat rouge #e51d32 (indicateurs du haut de la fiche société) : blanc-banknote.png, blanc-wallet.png, blanc-users.png, blanc-cpu.png, blanc-network.png.

Autres pictos disponibles : award, clock, codexml, factory, filecheck, flask, gauge, globe, mail, mappin, microscope, percent, phone, printer, scale, server, shieldcheck, target, trendingup.

`badges/` : les badges de statut de l'organigramme, fond transparent, hauteur 54 px (affichage à 18 px de haut) :

| Badge | Fichier | Affichage |
|---|---|---|
| « Active » (pastille #e51d32, texte blanc) | active.png | width="46" height="18" |
| « Active » sur carte rouge (pastille blanche, texte #e51d32) | blanc-active.png | width="46" height="18" |
| « Radiée AAAA » (pastille #484a50, texte blanc), de 2000 à 2030 | radiee-AAAA.png (ex. radiee-2021.png) | width="74" height="18" |

## Utilisation

Adresse d'un picto :

```
https://raw.githubusercontent.com/Inneancegit/picto-fiche-societe/main/png/<nom>.png
```

Dans la page HTML :

```html
<img src="https://raw.githubusercontent.com/Inneancegit/picto-fiche-societe/main/png/building.png" width="26" height="26" alt="" style="display:block;border:0;">
<img src="https://raw.githubusercontent.com/Inneancegit/picto-fiche-societe/main/badges/radiee-2021.png" width="74" height="18" alt="Radiée 2021" style="display:block;border:0;">
```

## Règles

- Ne pas renommer ni déplacer les fichiers : les courriels déjà envoyés pointent vers ces adresses.
- Ne pas recolorer ni retoucher un picto ; un picto manquant se génère depuis la charte (`make-pictos.js`, nom Lucide) puis s'ajoute ici au même format.
- L'aperçu de fichiers de l'app Claude bloque les images distantes : pour y voir la fiche, utiliser une copie où les pictos sont intégrés au fichier ; cette copie ne doit pas servir au copier-coller.
