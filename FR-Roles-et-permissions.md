> 🌐 [English](Roles-and-permissions) · **Français**

# 🔑 4. Rôles et permissions

| En un coup d'œil | |
|---|---|
| **Où** | Administration > Contrôle d'accès > Rôles et permissions (administrateurs) ; l'effet est visible partout |
| **Qui** | Tout le monde est concerné ; les administrateurs configurent |
| **Il vous faut** | Pour modifier les rôles : la permission de gérer les rôles |

## 4.1 La hiérarchie

<div align="justify">

Les rôles sont organisés en niveaux. Un niveau plus élevé signifie plus d'autorité, et personne ne peut créer, modifier ou suspendre une personne dont le niveau est supérieur au sien. Les rôles standard sont présentés ci-dessous ; votre organisation peut ajouter des rôles à n'importe quel niveau.

</div>

<p align="center">
  <img src="images-fr/roles_pyramid.png" alt="Figure 7. Les niveaux des rôles standard." width="600"><br>
  <em>Figure 7. Les niveaux des rôles standard.</em>
</p>

| Rôle | Niveau | Ce qu'il ajoute |
|---|---|---|
| Invité (Guest) | 10 | Accès surtout en lecture à ce qui est explicitement partagé. |
| Personnel (Staff) | 20 | Créer et suivre ses propres dossiers, travailler avec les fichiers, demander du matériel. |
| Chef d'équipe (Team leader) | 40 | Voir tous les dossiers, les assigner, mettre à jour les statuts, consulter les personnes et lire les rapports. |
| Responsable (Manager) | 60 | Créer et modifier des utilisateurs, clôturer des dossiers, restaurer des fichiers, gérer les archives et les actifs, approuver les sorties de matériel, consulter le journal d'audit, exporter données et rapports. |
| Administrateur (Administrator) | 100 | Tout, y compris les rôles, les paramètres de l'organisation et les tables de référence. |

## 4.2 Les permissions en termes simples

<div align="justify">

Une **permission** est une action précise, comme *téléverser des fichiers* ou *approuver une élimination*. Un **rôle** est un ensemble de permissions. La plateforme vérifie les permissions côté serveur pour chaque requête : masquer un bouton n'est donc pas la seule protection, et même une adresse devinée n'ouvrira pas ce que vous n'avez pas le droit de voir.

</div>

> [!NOTE]
> **Remarque**
> Si vous ne trouvez pas une entrée de menu ou un bouton qu'un collègue possède, vous n'avez probablement pas la permission correspondante. Demandez à votre administrateur plutôt que de demander à un collègue de partager son mot de passe.

## 4.3 Créer votre propre rôle (administrateurs)

1. Ouvrez **Administration > Contrôle d'accès > Rôles et permissions** et sélectionnez **Nouveau rôle**.
2. Donnez-lui un nom, une couleur et un **niveau**. Le niveau détermine qui peut gérer les personnes ayant ce rôle.
3. Cochez les permissions nécessaires, regroupées par domaine, puis enregistrez.
4. Choisissez les cartes du tableau de bord que le rôle voit. Les changements s'appliquent la prochaine fois que ces utilisateurs chargent une page.

> [!WARNING]
> **Avertissement**
> Donnez le niveau le plus bas qui convient. Un rôle de niveau élevé peut gérer toutes les personnes situées en dessous.

---
← [S'orienter dans l'application](FR-S-orienter-dans-l-application)  |  [Accueil](FR-Home)  |  [Assistance](FR-Assistance) →
