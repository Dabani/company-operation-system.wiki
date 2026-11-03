> 🌐 [English](IT-infrastructure) · **Français**

# 💻 7. Infrastructure IT

| En un coup d'œil | |
|---|---|
| **Où** | Infrastructure IT > Actifs, Registre des accès, Incidents |
| **Qui** | Tous les rôles demandent ; les responsables informatiques et les responsables approuvent et gèrent |
| **Permissions clés** | Voir les actifs ; gérer les actifs ; demander et approuver une sortie de matériel ; voir le registre des accès ; gérer les incidents |

## 7.1 Le registre des actifs

<div align="justify">

Le **registre des actifs** liste le matériel de l'organisation : ordinateurs portables, téléphones, serveurs, équipements réseau, supports de stockage et périphériques. Chaque actif a une étiquette, un nom, un type, un statut, un état, un emplacement et, lorsqu'il est utilisé, un détenteur. Les dates de garantie sont suivies afin que les garanties qui arrivent à échéance apparaissent dans les rapports.

</div>

| Statut | Signification |
|---|---|
| En stock | Disponible au magasin. |
| Assigné | Remis à une personne. |
| En réparation | En cours de réparation. |
| Hors site | En dehors des locaux (par exemple autorisé pour une mission de terrain). |
| Perdu / Volé | Déclaré manquant ; cela doit aussi être signalé comme incident. |
| Retiré | N'est plus utilisé ; conservé pour mémoire. |

| État | Signification |
|---|---|
| Neuf | Jamais utilisé. |
| Bon | Fonctionne bien. |
| Correct | Fonctionne avec une légère usure. |
| Médiocre | Demande une attention prochaine. |
| Endommagé | Ne convient plus à un usage normal. |

### Enregistrer, attribuer et retourner

1. Ouvrez **Infrastructure IT > Actifs > Registre des actifs** et sélectionnez **Enregistrer un actif**.
2. Renseignez l'étiquette, le nom, le type, le fabricant, le modèle, le numéro de série, l'emplacement, ainsi que les informations d'achat et de garantie, puis enregistrez.
3. Pour remettre l'actif à quelqu'un, attribuez-le à cette personne ; pour le récupérer, utilisez **Retourner en stock**. Chaque étape s'ajoute à l'historique de l'actif.

> [!NOTE]
> **Remarque**
> Un actif perdu ou volé se signale directement depuis sa fiche avec **Signaler perdu / volé** : un incident est ouvert immédiatement et les responsables sont alertés.

## 7.2 Sorties de matériel

<div align="justify">

Un équipement qui quitte les locaux doit être approuvé et suivi. Toute personne ayant la permission de demander peut le faire ; un approbateur autorisé décide.

</div>

1. Ouvrez **Infrastructure IT > Actifs > Sorties de matériel** et sélectionnez **Demander une sortie**.
2. Choisissez le matériel, puis indiquez l'objet, la destination, la date de départ et la date de retour prévue.
3. La demande part vers un approbateur (**En attente d'approbation**). Une fois approuvée, l'actif est **Hors des locaux**.
4. Quand l'équipement revient, marquez-le **Retourné**. Les articles non retournés à la date prévue sont signalés comme en retard sur les tableaux de bord et dans le rapport de direction.

| Statut de la sortie | Signification |
|---|---|
| En attente d'approbation | Demandée, en attente de décision. |
| Approuvé | Autorisée à sortir. |
| Rejeté | Non autorisée. |
| Hors des locaux | L'équipement est à l'extérieur. |
| Retourné | De retour dans les locaux. |
| Annulé | Retirée. |

## 7.3 Registre des accès

<div align="justify">

Le **registre des accès** consigne qui a accès à quel système ou ressource, par exemple la messagerie, le stockage de fichiers, la comptabilité, le VPN, le système RH ou le réseau, et à quel niveau (*lecture seule*, *lecture et écriture*, *administrateur*). Le revoir régulièrement fait apparaître les accès à retirer quand quelqu'un change de poste ou part. Votre organisation ajoute ses propres systèmes dans **Administration > Système > Tables de référence**.

</div>

## 7.4 Incidents

<div align="justify">

Signalez tout ce qui menace l'information ou l'activité : un ordinateur perdu, un e-mail suspect, une panne de service. Ouvrez **Infrastructure IT > Incidents**, décrivez ce qui s'est passé et choisissez la **gravité** (*Faible, Moyenne, Élevée, Critique*). L'incident devient un dossier : l'équipe est donc notifiée et l'historique est conservé. Les détails d'un incident ne sont visibles que des personnes qui le traitent.

</div>

> [!IMPORTANT]
> **Important**
> Signalez immédiatement un appareil perdu ou volé, même si vous n'êtes pas sûr(e). La rapidité limite les dégâts.

---
← [Fichiers contrôlés](FR-Fichiers-controles)  |  [Accueil](FR-Home)  |  [Archives et documents](FR-Archives-et-documents) →
