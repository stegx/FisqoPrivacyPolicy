# Politique de confidentialité — FISQO

*Dernière mise à jour : 2 août 2026*

> ⚠️ **Ce document doit être hébergé publiquement** (une URL accessible sans connexion,
> par exemple via Firebase Hosting ou GitHub Pages) avant toute publication sur le
> Play Store — Google exige un lien vers la politique de confidentialité dans la fiche
> de l'application. Une fois hébergé, mets à jour la constante
> `URL_POLITIQUE_CONFIDENTIALITE` dans
> `app/src/main/java/com/fisqo/app/ui/parametres/ParametresScreen.kt` avec l'URL réelle.

## 1. Qui sommes-nous

FISQO est une application de gestion financière de ménage. Cette politique décrit quelles
données personnelles sont collectées, pourquoi, comment elles sont protégées, et quels
droits tu peux exercer.

*(À compléter : nom légal de l'exploitant de l'application et coordonnées de contact —
courriel ou adresse — requis par la Loi 25 et le RGPD.)*

## 2. Données collectées

| Donnée | Pourquoi | Visible par |
|---|---|---|
| Nom, courriel | Identification du compte | Toi ; les membres de ton foyer (nom seulement) |
| Sources de revenu (montant, fréquence) | Calcul du reste à vivre | Toi seul·e ; ton conjoint si structure « Couple » |
| Obligations personnelles | Calcul du reste à vivre | Toi seul·e ; ton conjoint si structure « Couple » |
| Dépenses et budgets partagés | Suivi des finances du foyer | Tous les membres du foyer |
| Dépenses et budgets personnels | Suivi de tes finances individuelles | Toi seul·e, jamais les autres membres |
| Devise préférée | Affichage des montants | Toi seul·e |

Aucune donnée financière n'est utilisée à des fins publicitaires ni vendue à des tiers.

## 3. Où les données sont hébergées

Les données sont hébergées sur **Google Firebase / Cloud Firestore**. Google agit comme
sous-traitant de données. *(Précise ici la région Firestore configurée pour ton projet —
par exemple `northamerica-northeast1` — si tu veux documenter la résidence des données.)*

## 4. Sécurité

- Chaque foyer applique des règles de sécurité côté serveur (Firestore Security Rules) :
  un membre ne peut jamais lire les données financières personnelles d'un autre membre
  en dehors des cas explicitement prévus (ex. revenus visibles entre conjoints).
- Aucune donnée financière n'est journalisée (logs), même en version de développement.
- Les mots de passe sont gérés exclusivement par Firebase Authentication ; FISQO ne les
  stocke ni ne les voit jamais en clair.

## 5. Tes droits (Loi 25 — Québec, et RGPD — Union européenne)

Tu peux en tout temps, depuis l'écran **Paramètres** de l'application :

- **Consulter et corriger** tes informations personnelles (revenus, obligations, profil).
- **Exporter tes données** dans un fichier JSON structuré (droit à la portabilité).
- **Supprimer ton compte**, ce qui efface définitivement : ton profil, tes sources de
  revenu, tes obligations personnelles et tes budgets personnels. Si tu es la seule
  personne de ton foyer, le foyer est aussi supprimé ; si tu es admin d'un foyer
  comptant d'autres membres, le rôle d'admin est automatiquement transféré avant ton
  départ.

Les dépenses partagées que tu as créées restent dans l'historique financier du foyer
après ton départ, afin de ne pas fausser les comptes des membres restants.

## 6. Conservation des données

Les données sont conservées tant que le compte existe. La suppression de compte entraîne
un effacement immédiat et définitif des données listées à la section 5.

## 7. Contact

Pour toute question relative à cette politique ou pour exercer un droit non couvert par
l'application (ex. demande formelle d'accès), écris à *(courriel de contact à ajouter)*.

## 8. Modifications

Cette politique peut être mise à jour ; la date de dernière modification est indiquée en
haut de ce document.
