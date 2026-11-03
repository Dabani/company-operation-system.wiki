> 🌐 [English](Administration) · **Français**

# ⚙️ 11. Administration

| En un coup d'œil | |
|---|---|
| **Où** | Administration |
| **Qui** | Les administrateurs (certaines entrées aussi les responsables) |
| **Permissions clés** | Créer et modifier des utilisateurs ; suspendre des utilisateurs ; gérer les rôles ; gérer l'organisation, les départements, les emplacements et les tables de référence ; voir le journal d'audit |

## 11.1 Utilisateurs

<div align="justify">

Ouvrez **Administration > Contrôle d'accès > Utilisateurs**. La rangée de cartes en haut compte vos personnes selon leur situation et sert de filtre rapide : **Tous**, **Actifs**, **Invités**, **Invitation expirée**, **Suspendus**, **Jamais connectés** et **Inactifs depuis 90 jours**.

</div>

### Inviter une personne

1. Sélectionnez **Inviter un utilisateur**.
2. Saisissez le nom et l'adresse e-mail (l'adresse est enregistrée en minuscules), et éventuellement le téléphone, la langue, le département et la fonction.
3. Choisissez un ou plusieurs **rôles**. Vous ne pouvez choisir que des rôles de votre niveau ou d'un niveau inférieur.
4. Sélectionnez **Envoyer l'invitation**. COPS vous indique immédiatement si l'e-mail a été remis au serveur de messagerie.

> [!NOTE]
> **Remarque**
> La personne choisit elle-même son mot de passe grâce au lien. Vous ne le voyez ni ne le définissez jamais. L'invitation est valable sept jours et ne peut servir qu'une fois.

### Suivre les invitations

<div align="justify">

Les personnes qui n'ont pas activé leur compte apparaissent avec le statut **Invité** et une ligne indiquant jusqu'à quand l'invitation est valable, ou **Invitation expirée**. Sélectionnez une personne pour ouvrir le **panneau de détails** avec son profil, l'historique de l'invitation (quand elle a été envoyée, combien de fois) et, si vous pouvez voir le journal d'audit, son activité récente.

</div>

| Action | Comment | Effet |
|---|---|---|
| Renvoyer l'invitation | Menu de la ligne ou panneau de détails > **Renvoyer l'invitation** | Un nouveau lien est envoyé par e-mail et le précédent cesse de fonctionner. Possible une fois par minute. |
| Annuler une invitation | Menu de la ligne > **Annuler l'invitation** | Supprime un compte jamais activé. Impossible dès que la personne s'est connectée. |
| Suspendre | Menu de la ligne > **Suspendre** (demande un motif facultatif) | La personne est déconnectée immédiatement et ne peut plus se connecter. Les invitations en attente sont annulées. |
| Réactiver | Menu de la ligne > **Réactiver** | La personne peut se reconnecter. Si elle n'a jamais activé son compte, elle reçoit une nouvelle invitation. |
| Modifier | Icône crayon | Change le nom, les coordonnées, le département, la langue ou les rôles. Changer l'e-mail d'une personne encore invitée envoie l'invitation à la nouvelle adresse. |

### Agir sur plusieurs personnes à la fois

<div align="justify">

Cochez les cases à gauche des lignes. Une barre apparaît avec les actions groupées disponibles : **Renvoyer l'invitation**, **Réactiver**, **Suspendre** et **Annuler l'invitation**. Suspendre et annuler demandent une confirmation. À la fin, un récapitulatif indique combien de personnes ont été mises à jour et, pour celles qui ne l'ont pas été, la raison. Vous ne pouvez pas vous sélectionner vous-même.

</div>

### Importer des utilisateurs

<div align="justify">

Sélectionnez **Importer** et téléversez un fichier CSV ou Excel avec une personne par ligne et les colonnes `name`, `email`, `phone`, `role_code` et `department_code` (téléphone et département sont facultatifs). Chaque ligne valide crée un utilisateur et envoie une invitation ; les lignes en erreur sont listées avec leur numéro et les doublons dans le fichier sont ignorés. Le résultat indique aussi combien d'e-mails d'invitation n'ont pas pu être envoyés.

</div>

> [!TIP]
> **Astuce**
> Si de nombreuses invitations ne partent pas, vérifiez les paramètres de messagerie avec votre administrateur système, puis sélectionnez la carte **Invités**, cochez tout le monde et choisissez **Renvoyer l'invitation**.

## 11.2 Rôles et permissions

<div align="justify">

Voir le chapitre 4. Ouvrez **Administration > Contrôle d'accès > Rôles et permissions** pour voir la matrice des permissions, créer des rôles et choisir ce que chaque rôle peut faire et quelles cartes de tableau de bord il voit.

</div>

## 11.3 Organisation, départements et emplacements

- **Organisation > Profil.** Nom, logo, coordonnées, fuseau horaire et autres éléments d'identité. Le logo apparaît dans l'en-tête, sur la page de connexion et dans les e-mails. Tant que vous n'en téléversez pas, une icône neutre est utilisée.
- **Départements.** La structure de votre organisation. Dossiers, actifs et documents peuvent être rattachés à un département.
- **Emplacements.** Bâtiments, étages, bureaux et salles d'archives utilisés par les actifs et les documents.

## 11.4 Tables de référence

<div align="justify">

Chaque liste de choix de COPS (types de dossiers, priorités, statuts d'actifs, catégories de documents et bien d'autres) se trouve dans **Administration > Système > Tables de référence**. Votre organisation peut ainsi renommer une valeur, la traduire dans les quatre langues, changer sa couleur ou ajouter de nouvelles valeurs **sans aucune programmation**. Les valeurs sur lesquelles le système s'appuie ne peuvent pas être supprimées, seulement renommées ou masquées.

</div>

> [!WARNING]
> **Avertissement**
> Ne changez pas le sens d'une valeur dont dépendent les rapports, par exemple transformer *Résolu* en autre chose. Modifiez le libellé, pas la signification.

## 11.5 Journal d'audit

<div align="justify">

**Administration > Système > Journal d'audit** enregistre qui a fait quoi et quand : connexions, changements d'utilisateurs et de rôles, actions sur les fichiers, consultations et exports de rapports, et plus encore. Filtrez par personne, action ou date. Le journal ne peut pas être modifié. Utilisez-le pour répondre à des questions comme *Qui a restauré ce fichier ?* ou *Qui a exporté le rapport de formation ?*

</div>

## 11.6 Santé de la plateforme

<div align="justify">

Les administrateurs techniques peuvent vérifier que la plateforme fonctionne : l'adresse `/api/v1/health` répond par un simple *ok*, et les administrateurs connectés peuvent ouvrir `/api/v1/health/details` pour voir la base de données, le stockage, la file d'attente, le planificateur, la dernière sauvegarde vérifiée et les échecs récents de notifications. Le rapport **Livraison des notifications** montre les problèmes d'e-mails et de SMS.

</div>

---
← [Rapports](FR-Rapports)  |  [Accueil](FR-Home)  |  [Utiliser COPS en toute sécurité](FR-Utiliser-COPS-en-toute-securite) →
