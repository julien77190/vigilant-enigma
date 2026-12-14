# ⚡ JOE Électricité — Dépanneur Solo

Jeu de gestion et d'adresse sur le métier d'électricien dépanneur indépendant, autour de Dammarie-lès-Lys (77).

**Pour jouer :** ouvrir `index.html` dans un navigateur (ordinateur, tablette ou téléphone). Pas d'installation, pas de connexion internet. La partie se sauvegarde chaque jour dans le navigateur.

## Le principe

Du lundi 14 décembre 2026 au dimanche 3 janvier 2027 (fêtes comprises), tu es seul à la tête de JOE Électricité :

| Étape | Ce que tu fais | Ce que le jeu vérifie |
|---|---|---|
| 📞 Appels | Accepter ou décliner, choisir l'ordre des interventions | Le client attend un temps limité, l'urgence compte |
| 🚐 Route | Le camion roule sur la carte (Melun, Le Mée, Vaux-le-Pénil, Fontainebleau…) | Kilomètres = temps + carburant |
| 🦺 EPI | Choisir son équipement | Gants isolants classe 0, écran facial, VAT, cadenas, outils 1 000 V… et les pièges (tournevis testeur, bijoux) |
| 🔒 Consignation | Remettre les 5 étapes NF C 18-510 dans l'ordre | Séparer → condamner → identifier → VAT → MALT-CC. Possible de « bosser sous tension » pour gagner du temps… à tes risques |
| 🔎 Diagnostic | 4 mini-jeux | Différentiel qui saute (mégohmmètre, seuil 0,5 MΩ sous 500 V), circuit coupé (multimètre point par point), création de circuit (section / calibre / 30 mA type A), mise en sécurité (constats conformes ou non) |
| 🔧 Réparation | Utiliser le stock du camion | S'il manque une pièce : aller-retour au comptoir de Vaux-le-Pénil, ou provisoire et retour plus tard |
| 🧾 Facture | Choisir le déplacement et la TVA | Créneau fixé par l'heure d'arrivée, forfait déplacement + 1re heure, demi-heure entamée due, TVA 10 % (logement de plus de 2 ans) ou 20 % (neuf, local pro), déplacement « néant » sur un retour |

À côté : note Google (moyenne des avis), énergie (tu travailles seul : la nuit fatigue), santé, trésorerie, bilan chaque lundi, virements qui tardent, contrôle de TVA, investissements au bureau (mégohmmètre pro, fiches de premier appel, fiche Google…).

## Tarifs utilisés

La grille en vigueur depuis le 18/11/2026 :

| Créneau | Heure HT |
|---|---|
| Journée 8h–18h (samedi compris) | 65,00 € |
| Soirée 18h–22h | 90,00 € |
| Dimanche 8h–18h | 115,00 € |
| Nuit 22h–8h | 130,00 € |
| Dimanche nuit / jour férié | 145,00 € |

Déplacement 40,00 € HT standard / 50,00 € HT urgent. Les charges hebdomadaires, prix fournisseur et virements sont des **valeurs de jeu**, pas des chiffres réels.

---

# ⚡ Mission Sécurité — le jeu pour les visiteurs du site

Dossier `jeu-site/` : un mini-jeu d'arcade de 3 à 4 minutes, en haute définition, destiné aux **visiteurs du site de JOE Électricité**.

Le visiteur incarne Julien dans une maison en coupe. Il touche les dangers qui apparaissent (prise qui grésille, multiprise surchargée, fil dénudé, eau près d'une prise, enfant près d'une prise, disjoncteur déclenché, ampoule grillée), puis choisit le bon outil. Un danger ignoré peut prendre feu, et il faut alors l'extincteur CO₂ (jamais d'eau). Chaque danger réglé affiche un **conseil de sécurité**. L'écran final propose d'**appeler JOE Électricité**.

- 3 niveaux : *Samedi matin*, *Soirée d'hiver*, *Réveillon de Noël* (neige, guirlandes, sapin).
- Graphismes vectoriels nets à toutes les tailles (écrans Retina et 4K), camion JOE avec le logo, musique et bruitages générés dans le navigateur.
- Ordinateur, tablette et téléphone (à l'horizontale, avec un bouton plein écran).
- Aucun cookie, aucun traceur, aucun fichier externe : un seul fichier, `jeu-site/index.html`. Seuls le meilleur score et le réglage du son restent dans le navigateur.

## Mettre le jeu sur le site

1. Ouvrir `jeu-site/index.html` et régler le bloc `CONFIG` en haut du script : téléphone, et `contactUrl` pour afficher un bouton « Demander un devis » vers ta page contact.
2. Déposer le fichier sur l'hébergement, par exemple à l'adresse `https://ton-site.fr/jeu/`.
3. L'intégrer dans une page :

```html
<iframe src="/jeu/index.html" title="Mission Sécurité — le jeu de JOE Électricité"
        style="width:100%;aspect-ratio:16/9;border:0;border-radius:16px"
        allow="fullscreen" allowfullscreen loading="lazy"></iframe>
```

Les boutons de l'écran final ouvrent l'appel ou la page contact dans la fenêtre principale, pas dans le cadre.
