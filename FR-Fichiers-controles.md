> 🌐 [English](Controlled-files) · **Français**

# 📁 6. Fichiers contrôlés

| En un coup d'œil | |
|---|---|
| **Où** | Fichiers |
| **Qui** | Tous les rôles ayant des permissions sur les fichiers ; les administrateurs approuvent les suppressions |
| **Permissions clés** | Téléverser, voir, télécharger, remplacer, archiver, restaurer, demander la suppression, approuver la suppression, blocage légal |

## 6.1 Pourquoi les fichiers sont contrôlés

<div align="justify">

Un dossier partagé classique laisse n'importe qui tout supprimer. COPS non : chaque fichier a un propriétaire, un niveau d'accès et un historique, et chaque action est autorisée ou refusée selon vos permissions. Cela protège les preuves, les contrats et les données personnelles contre les pertes accidentelles ou non autorisées.

</div>

| Action | Ce qu'elle fait | Qui peut la faire |
|---|---|---|
| Téléverser | Ajoute un nouveau fichier (images comprises). | Les rôles ayant la permission de téléverser. |
| Voir | Ouvre le fichier ou ses détails. | Les rôles ayant la permission de voir. |
| Télécharger | Enregistre une copie sur votre appareil. | Les rôles ayant la permission de télécharger. |
| Remplacer | Met une nouvelle version à la place de la version actuelle ; l'historique conserve le changement. | Les rôles ayant la permission de remplacer. |
| Archiver | Sort un fichier de l'usage courant tout en le conservant. | Les rôles ayant la permission d'archiver. |
| Restaurer | Remet en service un fichier archivé. | Les responsables et au-dessus, par défaut. |
| Demander la suppression | Demande formellement le retrait d'un fichier. | Le propriétaire du fichier et les rôles autorisés. |
| Approuver la suppression | Statue sur une demande et l'exécute. | Les administrateurs ou les rôles ayant la permission d'approbation. |
| Blocage légal | Gèle un fichier pour qu'il ne puisse pas être supprimé. | Les rôles ayant la permission de blocage légal. |

## 6.2 Téléverser et retrouver des fichiers

1. Ouvrez **Fichiers** et sélectionnez **Téléverser des fichiers**.
2. Glissez votre fichier dans la zone ou choisissez-le sur votre appareil.
3. Renseignez les informations demandées et enregistrez.
4. Utilisez la recherche et les filtres pour retrouver les fichiers plus tard ; sélectionnez un nom pour voir ses détails et son historique.

> [!TIP]
> **Astuce**
> Utilisez des titres clairs. *Contrat - Fournisseur X - 2026* se retrouve plus facilement que *scan0012*.

## 6.3 Supprimer un fichier : une demande formelle

<div align="justify">

Un fichier ne peut être supprimé que par son **propriétaire** ou un **administrateur**, et uniquement après une demande formelle enregistrée. C'est voulu : cela laisse la trace de qui a demandé, qui a décidé et pourquoi.

</div>

<p align="center">
  <img src="images-fr/deletion_flow.png" alt="Figure 10. Le processus de suppression." width="626"><br>
  <em>Figure 10. Le processus de suppression.</em>
</p>

1. Ouvrez le fichier et sélectionnez **Demander la suppression**.
2. Expliquez le motif. La demande est enregistrée à votre nom et les approbateurs sont notifiés.
3. Un administrateur examine la demande. Les fichiers sous blocage légal ne peuvent pas être supprimés.
4. La décision est enregistrée. Si elle est approuvée, le fichier est retiré de l'usage ; si elle est rejetée, le demandeur reçoit le motif.

> [!WARNING]
> **Avertissement**
> Supprimer n'est pas un geste quotidien. Si vous voulez seulement faire le tri, utilisez **Archiver** : vous pourrez restaurer le fichier plus tard.

## 6.4 L'historique d'un fichier

<div align="justify">

Chaque téléversement, téléchargement, remplacement, archivage, restauration et décision est listé avec la personne et l'heure. Les administrateurs retrouvent aussi ces événements dans le journal d'audit.

</div>

---
← [Assistance](FR-Assistance)  |  [Accueil](FR-Home)  |  [Infrastructure IT](FR-Infrastructure-IT) →
