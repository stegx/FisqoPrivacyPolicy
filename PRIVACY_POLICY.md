# Politique de confidentialité — FISQO

*Dernière mise à jour : 14 décembre 2026*

## 1. Qui sommes-nous

FISQO est une application de gestion financière de ménage. Cette politique décrit quelles
données personnelles sont collectées, pourquoi, qui peut les voir, comment elles sont
protégées, et quels droits tu peux exercer.

Responsable de la protection des renseignements personnels : Francis Grégoire,
*fisqo.app@gmail.com*

## 2. Données collectées

« Ton conjoint » désigne l'autre membre d'un foyer de type « Couple ».

| Donnée | Pourquoi | Accessible à |
|---|---|---|
| Nom, courriel | Identification du compte | Toi ; les membres de ton foyer |
| Date de naissance et photo de profil (facultatives) | Personnalisation du profil | Toi ; les membres de ton foyer |
| Préférences (devise, notifications) et part manuelle des dépenses | Fonctionnement de l'application | Toi ; les membres de ton foyer |
| Sources de revenu (montant, fréquence) | Calcul du reste à vivre et du partage des dépenses | Toi ; ton conjoint |
| Total mensuel de tes revenus ponctuels, par catégorie | Partage des dépenses selon le revenu | Toi ; ton conjoint |
| Salaire brut annuel (facultatif) | Estimation de ta capacité d'achat d'une maison | Toi ; ton conjoint |
| Obligations personnelles | Calcul du reste à vivre | Toi ; ton conjoint |
| Dépenses, budgets, obligations, objectifs, comptes et règlements du foyer | Suivi des finances du foyer | Tous les membres du foyer |
| Dépenses, budgets, objectifs et catégories personnels | Suivi de tes finances individuelles | Toi seul·e |
| Montant et date de tes versements personnels dans un compte d'investissement du foyer | Progression des objectifs du foyer | Tous les membres du foyer |
| Total mensuel de tes dépenses personnelles (facultatif, désactivé par défaut) | Estimation du budget d'une maison à deux | Ton conjoint, seulement si tu actives ce partage |
| Projets d'achat de maison (prix, mise de fonds, soldes de crédit, loyer) | Estimation de ta capacité d'achat | Toi seul·e |
| Paiements détectés dans tes notifications (facultatif, voir section 3) | Ajout rapide de tes transactions | Toi seul·e, tant que tu ne les ajoutes pas au foyer |
| 4 derniers chiffres de tes cartes (facultatif) | Reconnaître la carte utilisée pour un paiement | Toi ; les membres du foyer pour les cartes d'un compte commun |

Dans un projet d'achat, tu peux aussi entrer le nom, les revenus ou les dettes d'autres
acheteurs. Assure-toi d'avoir leur accord : toi seul·e vois ces renseignements.

Aucune donnée n'est utilisée à des fins publicitaires ni vendue à des tiers.

## 3. Détection des paiements dans les notifications

Cette fonction est **facultative**. Elle ne marche que si tu accordes à FISQO l'accès aux
notifications d'Android.

- **Ce qui est analysé** : seulement les notifications de Google Wallet et des applications
  bancaires compatibles. Android donne techniquement accès à toutes les notifications ; FISQO
  écarte celles des autres applications sans en lire le contenu.
- **Où** : l'analyse se fait sur ton téléphone. Le texte des notifications n'est ni conservé
  ni envoyé.
- **Ce qui est conservé** : le commerçant, le montant, la date et l'heure, le type
  d'opération, l'application d'origine et les 4 derniers chiffres de la carte, s'ils sont
  affichés. Le nom du destinataire d'un virement n'est jamais conservé.
- **Combien de temps** : dans ton compte, jusqu'à ce que tu ajoutes ou ignores le paiement.
  Ton téléphone garde aussi un identifiant de chaque paiement pendant 30 jours, pour ne pas
  te le proposer deux fois.
- **Achats d'un compte commun** : si tu as associé une carte à un compte commun du foyer, les
  achats faits avec cette carte sont ajoutés automatiquement aux dépenses du foyer, donc
  visibles par ses membres.

Tu peux choisir les applications analysées ou désactiver la détection en tout temps dans
**Réglages**, ou retirer l'accès dans les paramètres d'Android.

## 4. Hébergement et services tiers

- **Google Firebase** héberge tes données et agit comme sous-traitant. La base de données
  (Cloud Firestore) est située à Montréal (`northamerica-northeast1`). Firebase gère aussi la
  connexion à ton compte et l'hébergement de ta photo ; ces services peuvent traiter des
  données à l'extérieur du Québec.
- **Logos des commerçants** : pour afficher un logo, l'application demande à Google l'icône du
  site du commerçant (par exemple `iga.net`). Google reçoit alors le nom de ce site et ton
  adresse IP, mais aucun montant, aucune date ni aucun renseignement de ton compte FISQO.
- **Sauvegarde Android** : si tu as activé la sauvegarde de ton téléphone, Android peut copier
  les réglages locaux de FISQO dans ton compte Google. La copie locale de tes transactions en
  est exclue.

## 5. Sécurité

- Des règles appliquées par le serveur (Firestore Security Rules) limitent l'accès à chaque
  donnée aux personnes indiquées à la section 2.
- La version publiée de l'application n'écrit aucun montant ni texte de notification dans les
  journaux du téléphone.
- Les mots de passe sont gérés exclusivement par Firebase Authentication ; FISQO ne les
  conserve pas.
- Si tu verrouilles l'application par biométrie, la vérification est faite par Android. FISQO
  n'a jamais accès à ton empreinte ni à ton visage.

## 6. Tes droits (Loi 25 — Québec, et RGPD — Union européenne)

Tu peux en tout temps, dans l'application :

- **Consulter et corriger** tes informations personnelles.
- **Exporter tes données** depuis **Réglages** : un fichier JSON structuré qui contient toutes
  tes données personnelles (droit à la portabilité), ou un CSV de tes transactions et budgets.
- **Retirer ton consentement** à la détection des paiements ou au partage du total de tes
  dépenses avec ton conjoint.
- **Supprimer ton compte** depuis **Réglages**. Cela efface définitivement ton profil et ta
  photo, tes revenus, tes obligations, budgets, objectifs, catégories et transactions
  personnels, tes projets d'achat et tes paiements détectés.

Si tu es la seule personne de ton foyer, le foyer est aussi supprimé. Si tu en es l'admin et
qu'il compte d'autres membres, ce rôle est transféré automatiquement avant ton départ.

Les dépenses partagées et les règlements que tu as enregistrés restent dans l'historique du
foyer après ton départ, afin de ne pas fausser les comptes des autres membres.

Tu peux aussi porter plainte auprès de la Commission d'accès à l'information du Québec ou de
l'autorité de protection des données de ton pays.

## 7. Conservation des données

Les données sont conservées tant que ton compte existe. La suppression du compte efface les
données énumérées à la section 6. Les réglages gardés sur ton téléphone disparaissent quand tu
désinstalles l'application.

## 8. Contact

Pour toute question, ou pour exercer un droit non couvert par l'application (par exemple une
demande formelle d'accès), écris à *fisqo.app@gmail.com*.

## 9. Modifications

Cette politique peut être mise à jour ; la date de dernière modification est indiquée en haut
de ce document.
