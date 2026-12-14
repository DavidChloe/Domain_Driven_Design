# Domain Driven Design — Projet fil rouge : Neck Life

## Contexte

### Présentation de Neck Life

Neck Life est un projet composé d'un bijou connecté (un collier) qui détecte automatiquement les chutes et prévient les proches en leur donnant la géolocalisation de la personne qui a chuté. Une application mobile compagnon reçoit les signalements du collier en Bluetooth (BLE) et gère l'alerte.

### Scénario métier retenu

Tous les livrables portent sur **un seul scénario** :

> **Une chute est détectée, le porteur ne répond pas, et un aidant prend l'alerte en charge.**

Mme Martin, porteuse du collier, chute chez elle. Elle ne répond pas à la vérification « Tout va bien ? ». Sa fille (aidant de rang 1) est prévenue par SMS mais ne réagit pas ; au bout de 5 min, son voisin (aidant de rang 2) est prévenu, prend l'alerte en charge, appelle Mme Martin, se rend chez elle puis clôture l'alerte.

---

## 1. Explorer et modéliser le domaine métier

### 1.1 Domain Storytelling

![Domain Storytelling — chute détectée, prise en charge par le voisin](images/01-domain-storytelling.png)

*Les acteurs sont dans des ovales bleus et les work objects dans des rectangles jaunes. Chaque flèche porte son numéro d'ordre.*

Légende du schéma :

1. Le collier **détecte** une chute du porteur.
2. Le collier **transmet** le signalement de chute à l'application.
3. L'application **capture** la position du porteur.
4. L'application **demande** une vérification « Tout va bien ? » au porteur.
5. À la fin du délai de vérification, l'application **déclenche** l'alerte.
6. L'application **envoie** l'alerte par SMS à l'aidant 1 (sa fille).
7. Au bout de 5 min, l'application **escalade** l'alerte par SMS à l'aidant 2 (son voisin).
8. L'aidant 2 **prend en charge** l'alerte dans l'application.
9. L'aidant 2 **appelle** le porteur.
10. L'aidant 2 **se rend** au domicile du porteur.
11. L'aidant 2 **clôture** l'alerte dans l'application, avec son issue.
12. L'application **enregistre** l'alerte dans l'historique.

Conformément aux règles du Domain Storytelling, ce schéma ne contient pas de conditionnel : les variantes (SOS, fausse alerte, cercle épuisé) sont des scénarios distincts, traités par l'Example Mapping.

### 1.2 Example Mapping

![Example Mapping](images/02-example-mapping.png)

**User story** (carte jaune)

> En tant que porteur du collier, je veux que mes aidants soient alertés quand je chute et ne réponds pas, afin d'être secouru vite sans déranger mes proches pour rien.

**Règles** (cartes bleues) et **exemples** (cartes vertes, au format Étant donné / Quand / Alors)

| Règle | Exemples |
| --- | --- |
| **R1.** Après une chute détectée, le porteur a 30 s pour dire qu'il va bien ; sinon l'alerte est déclenchée. | • Étant donné une chute détectée à 10 h 00 min 00 s, quand Mme Martin appuie sur « Je vais bien » à 12 s, alors l'alerte est annulée et aucun SMS ne part.<br>• Étant donné une chute détectée à 10 h 00 min 00 s, quand Mme Martin n'a pas répondu à 30 s, alors l'alerte est déclenchée et sa fille (aidant de rang 1) reçoit un SMS.<br>• Étant donné une alerte déjà déclenchée à 30 s, quand Mme Martin appuie sur « Je vais bien » à 31 s, alors c'est refusé : l'alerte suit son cours. |
| **R2.** Un SOS (bouton du collier ou de l'application) déclenche l'alerte immédiatement, sans vérification. | • Étant donné Mme Martin qui appuie sur le bouton du collier, quand le SOS est reçu, alors sa fille reçoit le SMS tout de suite. |
| **R3.** La position est capturée une seule fois, au signalement ; l'alerte n'attend jamais la position. | • Étant donné une chute en extérieur, quand l'alerte part, alors le SMS contient la position avec sa précision (12 m).<br>• Étant donné une chute en intérieur sans signal GPS, quand l'alerte part, alors le SMS indique « position inconnue ». |
| **R4.** Sans prise en charge 5 min après la dernière notification, l'alerte est escaladée à l'aidant suivant du cercle. | • Étant donné la fille notifiée à 10 h 00 min 30 s, quand personne n'a pris l'alerte à 10 h 05 min 30 s, alors le voisin (rang 2) reçoit le SMS.<br>• Étant donné le dernier aidant du cercle notifié depuis 5 min, quand personne ne répond, alors le cercle est épuisé (voir question 1). |
| **R5.** Seul un aidant notifié peut prendre l'alerte en charge, et seul ce responsable peut la clôturer, avec une issue. | • Étant donné l'alerte envoyée à la fille seulement, quand le voisin essaie de la prendre en charge, alors c'est refusé.<br>• Étant donné l'alerte prise en charge par le voisin, quand il la clôture avec l'issue « porteur aidé », alors l'alerte est clôturée ; si la fille essaie, c'est refusé. |

**Questions en suspens** (cartes rouges)

1. Que fait-on quand tout le cercle est épuisé : appel automatique au 112 ? Qui en porte la responsabilité ?
2. Que se passe-t-il si le téléphone est hors de portée BLE du collier au moment de la chute ?
3. Qui valide les délais de 30 s et 5 min (équipe, ergothérapeute, utilisateurs test) ?
4. Le porteur peut-il encore annuler une alerte déjà envoyée (« fausse alerte, je vais bien ») ? *Décision provisoire : non, c'est l'aidant responsable qui clôture avec l'issue « fausse alerte ».*

### 1.3 Event Storming (Process Level)

![Event Storming — « Une chute est détectée et un aidant prend l'alerte en charge »](images/03-event-storming.png)

Légende, avec le vocabulaire du cours :

| Couleur | Élément |
| --- | --- |
| Orange | Évènements (faits passés qui changent l'état du système) |
| Bleu | Commandes |
| Jaune foncé | Acteurs (personas) |
| Lilas | Policies (« Quand… alors… ») |
| Vert clair | Read models (vues utiles à la décision) |
| Rose | Systèmes externes |
| Jaune clair | Agrégats et concepts |
| Violet foncé | Hot spots (frictions, questions ouvertes) — ◆ = prioritaire |
| Vert foncé | Opportunités |

Déroulé chronologique (retranscription du tableau) :

| # | Acteur / système | Commande | Évènement | Policy déclenchée | Hot spot |
| --- | --- | --- | --- | --- | --- |
| 0a | Porteur | Ajouter un aidant au cercle | Aidant ajouté au cercle | — | L'aidant doit-il consentir à recevoir des SMS ? |
| 0b | Porteur | Appairer le collier | Collier appairé | — | — |
| 1 | Collier (firmware) | — | Chute détectée | Quand chute détectée → capturer la position et démarrer la vérification | ◆ Téléphone hors de portée BLE ? |
| 1′ | Porteur | Appuyer sur SOS | SOS reçu | Quand SOS reçu → déclencher l'alerte sans vérification | Appui accidentel ? |
| 2 | Géolocalisation du téléphone | Capturer la position | Position capturée | — | Pas de GPS en intérieur |
| 3 | Application | Démarrer la vérification | Vérification démarrée | Quand 30 s sans réponse → déclencher l'alerte | Porteur malentendant ? |
| 4 | Porteur | Confirmer que tout va bien | Alerte annulée | — | — |
| 5 | Application | Déclencher l'alerte | Alerte déclenchée | Quand alerte déclenchée → notifier l'aidant de rang 1 | — |
| 6 | Application | Notifier un aidant | Aidant notifié | Quand aidant notifié → envoyer le SMS | — |
| 7 | Passerelle SMS | Envoyer le SMS | SMS envoyé | — | SMS non délivré : escalader tout de suite ? |
| 8 | Planificateur | Escalader l'alerte | Aidant notifié (rang suivant) | Quand 5 min sans prise en charge → escalader | — |
| 9 | Planificateur | Escalader l'alerte | Cercle épuisé | — | ◆ Cercle épuisé : appeler le 112 automatiquement ? |
| 10 | Aidant | Prendre en charge l'alerte | Alerte prise en charge | Quand prise en charge → prévenir les autres aidants notifiés | — |
| 11 | Aidant | Clôturer l'alerte | Alerte clôturée | Quand alerte clôturée → l'ajouter à l'historique | — |
| 12 | Collier (firmware) | — | Batterie du collier faible | Quand batterie faible → rappeler au porteur de recharger | — |

Read models : écran « Cercle d'aidants », écran « Tout va bien ? » avec compte à rebours, liste des alertes sans prise en charge (planificateur), SMS avec lien et position, fiche de l'alerte (heure, position), tableau de bord de l'application.

Opportunités : faire vibrer le collier pendant la vérification, prise en charge en un clic depuis le SMS, historique des chutes partagé avec le médecin, rappel de recharge via le compagnon du quotidien.

Agrégats repérés : **Alerte**, Cercle d'aidants, Collier, Position.

---

## 2. Découper les frontières du métier

### 2.1 Bounded contexts et context distillation

Chaque bounded context correspond à un sous-domaine (1 bounded context = 1 subdomain).

| Bounded context | Responsabilité dans le scénario | Type | Pourquoi ce type |
| --- | --- | --- | --- |
| **Gestion des alertes** | Vérification, déclenchement, notification, escalade, prise en charge, clôture, historique | **Core** | C'est ce qui différencie Neck Life : les règles de vérification et d'escalade sont propres au produit et portent toute la valeur. Budget et meilleures ressources ici. |
| Collier & appairage | Appairage BLE chiffré, réception des signalements (chute, SOS), batterie | Supporting | Indispensable au produit et spécifique à notre collier, mais sans règle métier différenciante : il transporte des signalements. |
| Cercle d'aidants | Aidants du porteur, coordonnées, consentement, ordre d'escalade | Supporting | Nécessaire au core, mais c'est essentiellement de la gestion de données (CRUD). |
| Géolocalisation | Obtenir la position une fois, au signalement | Generic | Problème résolu par le système du téléphone ; aucune différenciation. |
| Envoi de SMS | Envoyer les SMS d'alerte, savoir s'ils sont délivrés | Generic | Confié à un fournisseur externe (passerelle SMS). |

Hors périmètre de l'application : le **firmware du collier** (détection de la chute par l'accéléromètre), développé par l'équipe électronique du labo robotique dans le cadre d'un partenariat.

### 2.2 Context Mapping
  
  ![Context Mapping —](images/04-context-mapping.png)
  

| Relation | Pattern | Justification |
| --- | --- | --- |
| Firmware du collier ↔ Collier & appairage | Partnership | Les deux équipes (électronique et dev) font évoluer ensemble le format des trames BLE et se coordonnent à chaque Ydays. |
| Collier & appairage → Gestion des alertes | Customer / Supplier + Published Language | Les alertes (customer) expriment leurs besoins ; le collier (supplier) publie des signalements documentés : chute, SOS collier, batterie faible. |
| Cercle d'aidants → Gestion des alertes | Open Host Service + Published Language | Le cercle expose un service unique « aidants à prévenir pour ce porteur, triés par rang », qui renvoie un format documenté (id, numéro, rang). |
| Géolocalisation → Gestion des alertes | Conformist | Le modèle du téléphone (latitude, longitude, précision) convient tel quel ; le traduire n'apporterait rien. |
| Envoi de SMS → Gestion des alertes | Anticorruption Layer | Le modèle du fournisseur SMS (statuts, codes d'erreur, format d'API) ne doit pas entrer dans le core ; une couche de traduction l'isole et permet de changer de fournisseur. |

---

## 3. Traduire le langage métier

### 3.1 Ubiquitous language du core domain (Gestion des alertes)

<table>
  <thead>
    <tr>
      <th>Terme métier</th>
      <th>Définition dans ce contexte</th>
      <th>Nom dans le code</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background-color:#ea9999">
      <td>Porteur</td>
      <td>La personne qui porte le collier et que l'alerte protège. Ici, un simple identifiant.</td>
      <td><code>IdPorteur</code></td>
    </tr>
    <tr style="background-color:#b6d7a8">
      <td>Aidant</td>
      <td>Un proche prévenu en cas d'alerte (famille, voisin).</td>
      <td><code>IdAidant</code>, <code>AidantAPrevenir</code></td>
    </tr>
    <tr style="background-color:#b6d7a8">
      <td>Cercle d'aidants</td>
      <td>La liste ordonnée des aidants d'un porteur, copiée au moment du signalement.</td>
      <td><code>CercleAidants</code></td>
    </tr>
    <tr style="background-color:#b6d7a8">
      <td>Rang</td>
      <td>La place d'un aidant dans l'ordre d'escalade (1 = prévenu en premier).</td>
      <td><code>rang</code></td>
    </tr>
    <tr style="background-color:#a8ced7">
      <td>Signalement</td>
      <td>Ce qui fait naître une alerte : une chute détectée ou un SOS.</td>
      <td><code>Alerte.signaler()</code></td>
    </tr>
    <tr style="background-color:#a8ced7">
      <td>Déclencheur</td>
      <td>L'origine du signalement : chute détectée, SOS collier ou SOS application.</td>
      <td><code>Declencheur</code></td>
    </tr>
    <tr style="background-color:#a8ced7">
      <td>SOS</td>
      <td>Appel à l'aide volontaire du porteur : l'alerte part sans vérification.</td>
      <td><code>Declencheur.est_un_sos</code></td>
    </tr>
    <tr style="background-color:#fff2cc">
      <td>Vérification</td>
      <td>Les 30 s pendant lesquelles le porteur peut dire qu'il va bien.</td>
      <td><code>EN_VERIFICATION</code>, <code>DELAI_VERIFICATION</code></td>
    </tr>
    <tr style="background-color:#fff2cc">
      <td>Annulation</td>
      <td>Le porteur confirme qu'il va bien pendant la vérification ; aucun aidant n'est prévenu.</td>
      <td><code>confirmer_que_tout_va_bien()</code>, <code>ANNULEE</code>, <code>AlerteAnnulee</code></td>
    </tr>
    <tr style="background-color:#fff2cc">
      <td>Déclencher</td>
      <td>Faire partir l'alerte vers le cercle d'aidants.</td>
      <td><code>declencher()</code>, <code>DECLENCHEE</code>, <code>AlerteDeclenchee</code></td>
    </tr>
    <tr style="background-color:#ea9999">
      <td>Notification</td>
      <td>L'envoi de l'alerte à un aidant précis, à un instant donné.</td>
      <td><code>Notification</code>, <code>AidantNotifie</code></td>
    </tr>
    <tr style="background-color:#fff2cc">
      <td>Escalade</td>
      <td>Notifier l'aidant de rang suivant quand personne n'a pris l'alerte en charge 5 min après la dernière notification.</td>
      <td><code>escalader()</code>, <code>DELAI_ESCALADE</code></td>
    </tr>
    <tr style="background-color:#fff2cc">
      <td>Cercle épuisé</td>
      <td>Tous les aidants ont été notifiés, aucun n'a pris l'alerte en charge.</td>
      <td><code>CercleEpuise</code> (évènement)</td>
    </tr>
    <tr style="background-color:#fff2cc">
      <td>Prise en charge</td>
      <td>Un aidant notifié déclare s'occuper de l'alerte ; il en devient le responsable.</td>
      <td><code>prendre_en_charge()</code>, <code>responsable</code>, <code>PRISE_EN_CHARGE</code></td>
    </tr>
    <tr style="background-color:#fff2cc">
      <td>Clôture, issue</td>
      <td>Fin de l'alerte décidée par le responsable, avec son issue : porteur aidé, secours appelés ou fausse alerte.</td>
      <td><code>cloturer()</code>, <code>CLOTUREE</code>, <code>Issue</code></td>
    </tr>
    <tr style="background-color:#fff2cc">
      <td>Fausse alerte</td>
      <td>Une alerte déclenchée alors que le porteur n'avait pas besoin d'aide, constatée par le responsable à la clôture.</td>
      <td><code>Issue.FAUSSE_ALERTE</code></td>
    </tr>
    <tr>
      <td>Position</td>
      <td>Coordonnées et précision captées une seule fois, au signalement.</td>
      <td><code>Position</code></td>
    </tr>
  </tbody>
</table>

Statuts d'une alerte (`StatutAlerte`, une alerte est toujours dans un seul de ces 5 statuts) :

### Un même mot, plusieurs sens selon le contexte

Ces différences de sens confirment le découpage en bounded contexts de la partie 2.

<table>
  <thead>
    <tr>
      <th>Terme</th>
      <th style="background-color:#fff2cc">Gestion des alertes</th>
      <th style="background-color:#a8ced7">Collier &amp; appairage / firmware</th>
      <th style="background-color:#b6d7a8">Cercle d'aidants</th>
      <th style="background-color:#ea9999">Envoi de SMS</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Chute</td>
      <td style="background-color:#fff2cc">Un déclencheur parmi trois</td>
      <td style="background-color:#a8ced7">Un pic d'accélération suivi d'immobilité au-delà d'un seuil</td>
      <td style="background-color:#b6d7a8">—</td>
      <td style="background-color:#ea9999">—</td>
    </tr>
    <tr>
      <td>Alerte</td>
      <td style="background-color:#fff2cc">L'agrégat central, avec son cycle de vie</td>
      <td style="background-color:#a8ced7">Une trame BLE à transmettre</td>
      <td style="background-color:#b6d7a8">—</td>
      <td style="background-color:#ea9999">Un message à envoyer</td>
    </tr>
    <tr>
      <td>Aidant</td>
      <td style="background-color:#fff2cc">Un identifiant, un numéro, un rang</td>
      <td style="background-color:#a8ced7">—</td>
      <td style="background-color:#b6d7a8">Une personne : nom, lien avec le porteur, coordonnées, consentement</td>
      <td style="background-color:#ea9999">Un destinataire (un numéro)</td>
    </tr>
    <tr>
      <td>Porteur</td>
      <td style="background-color:#fff2cc">Un identifiant</td>
      <td style="background-color:#a8ced7">Le propriétaire du collier appairé</td>
      <td style="background-color:#b6d7a8">La personne protégée, avec son profil</td>
      <td style="background-color:#ea9999">—</td>
    </tr>
  </tbody>
</table>

**Mots à éviter dans ce contexte :** *urgence* (ambigu : SOS ou alerte ?), *contact* (on dit aidant), *patient* (le porteur n'est pas un patient), *notification push* (le canal principal est le SMS ; une notification = un envoi à un aidant).

**Pourquoi le code est en français.** L'ubiquitous language doit se retrouver tel quel dans le code. Traduire en `Alert` ou `Caregiver` recréerait la traduction métier/tech que le DDD veut supprimer et entraînerait de la confusion. Seuls les accents sont retirés des identifiants.

---

## 4. Concevoir le code

### 4.1 Value objects et entities du core domain

| Objet | Brique | Pourquoi | Règle protégée dans l'objet |
| --- | --- | --- | --- |
| `Position` | Value object | Deux positions identiques sont interchangeables | Latitude dans [-90 ; 90], longitude dans [-180 ; 180] ; précision ≥ 0 |
| `NumeroTelephone` | Value object | Défini par sa seule valeur | Format international E.164 (+33…), celui qu'exige l'envoi de SMS |
| `AidantAPrevenir` | Value object | Un aidant vu par les alertes : id, numéro, rang | Rang ≥ 1 |
| `CercleAidants` | Value object | Copie figée au signalement | Au moins un aidant ; rangs uniques ; toujours trié par rang |
| `Declencheur`, `StatutAlerte`, `Issue` | Value objects (énumérations) | Ensembles fermés de valeurs | Une alerte est dans un seul statut parmi 5 |
| `IdAlerte`, `IdPorteur`, `IdAidant` | Value objects | Identifiants typés | Impossible de passer un `IdAidant` à la place d'un `IdPorteur` |
| `Notification` | Entity (dans l'agrégat) | Identifiée par l'aidant notifié ; n'existe qu'à travers son alerte | Créée uniquement par l'alerte |
| `Alerte` | Entity, racine d'agrégat | Garde son identité du signalement à la clôture | R1 à R5 de l'Example Mapping (voir ci-dessous) |

Le cercle d'aidants est **copié** dans l'alerte au signalement : l'agrégat `Alerte` ne référence pas l'agrégat du contexte Cercle d'aidants, et une modification du cercle pendant une alerte en cours ne la perturbe pas.

### 4.2 Les règles de l'Example Mapping deviennent des invariants de `Alerte`

- **R1** : `confirmer_que_tout_va_bien()` est refusée après 30 s ; `declencher()` est refusée avant 30 s (sauf SOS).
- **R2** : `Alerte.signaler()` déclenche directement l'alerte si le déclencheur est un SOS.
- **R3** : la position n'a pas de setter. Elle est rattachée une seule fois par `rattacher_position()`, refusée si une position est déjà présente. L'alerte peut être déclenchée sans position (le SMS indique alors « position inconnue »).
- **R4** : `escalader()` est refusée moins de 5 min après la dernière notification et produit l'évènement `CercleEpuise` après le dernier rang.
- **R5** : `prendre_en_charge()` exige un aidant notifié ; `cloturer()` exige le responsable et une issue.

Les statuts ne changent que par ces méthodes, qui portent les noms des commandes de l'Event Storming et enregistrent les domain events correspondants (`AlerteAnnulee`, `AlerteDeclenchee`, `AidantNotifie`, `CercleEpuise`, `AlertePriseEnCharge`, `AlerteCloturee`).

Les délais concernent plusieurs alertes à la fois : c'est le domain service `SurveillanceDesDelais`, appelé régulièrement par le planificateur, qui les fait respecter en passant par le repository `AlerteRepository`.

`Alerte.signaler()` est une **factory method** : elle applique les règles de création (statut initial selon le déclencheur). La `FabriqueAlerte` (factory class) l'utilise quand il faut d'abord récupérer le cercle d'aidants auprès du contexte Cercle d'aidants.

---

## Bonus — Diagramme UML du core domain 

### Machine à états de l'agrégat `Alerte`

```mermaid
stateDiagram-v2
    direction LR
    [*] --> EN_VERIFICATION : signaler() — chute détectée
    [*] --> DECLENCHEE : signaler() — SOS
    EN_VERIFICATION --> ANNULEE : confirmer_que_tout_va_bien()
    EN_VERIFICATION --> DECLENCHEE : délai 30 s écoulé
    DECLENCHEE --> PRISE_EN_CHARGE : prendre_en_charge(aidant)
    PRISE_EN_CHARGE --> CLOTUREE : cloturer(responsable, issue)
    ANNULEE --> [*]
    CLOTUREE --> [*]

    note right of EN_VERIFICATION : Le porteur a 30 s\npour répondre
    note right of DECLENCHEE : Escalade toutes les 5 min\njusqu'à prise en charge
```

### Diagramme de classes DDD

```mermaid
classDiagram
    direction TB

    %% ═══ AGGREGATE ROOT ═══
    class Alerte {
        <<aggregate root>>
        +IdAlerte id
        +IdPorteur idPorteur
        +Declencheur declencheur
        +StatutAlerte statut
        +Position position
        +CercleAidants cercle
        +IdAidant responsable
        +Issue issue
        +DateTime dateSignalement
        +List~Notification~ notifications
        +signaler(IdPorteur, Declencheur, CercleAidants) Alerte
        +rattacher_position(Position)
        +confirmer_que_tout_va_bien()
        +declencher()
        +escalader()
        +prendre_en_charge(IdAidant)
        +cloturer(IdAidant, Issue)
    }

    %% ═══ ENTITY (interne à l'agrégat) ═══
    class Notification {
        <<entity>>
        +IdAidant idAidant
        +NumeroTelephone numero
        +DateTime dateNotification
    }

    %% ═══ VALUE OBJECTS ═══
    class CercleAidants {
        <<value object>>
        +List~AidantAPrevenir~ aidants
        +aidantDuRang(int) AidantAPrevenir
        +rangSuivant(int) int
        +estEpuise(int) bool
    }

    class AidantAPrevenir {
        <<value object>>
        +IdAidant id
        +NumeroTelephone numero
        +int rang
    }

    class Position {
        <<value object>>
        +float latitude
        +float longitude
        +float precision
    }

    class NumeroTelephone {
        <<value object>>
        +String valeur
    }

    class IdAlerte {
        <<value object>>
        +String valeur
    }

    class IdPorteur {
        <<value object>>
        +String valeur
    }

    class IdAidant {
        <<value object>>
        +String valeur
    }

    %% ═══ ÉNUMÉRATIONS ═══
    class Declencheur {
        <<enumeration>>
        CHUTE_DETECTEE
        SOS_COLLIER
        SOS_APPLICATION
        +estUnSos() bool
    }

    class StatutAlerte {
        <<enumeration>>
        EN_VERIFICATION
        ANNULEE
        DECLENCHEE
        PRISE_EN_CHARGE
        CLOTUREE
    }

    class Issue {
        <<enumeration>>
        PORTEUR_AIDE
        SECOURS_APPELES
        FAUSSE_ALERTE
    }

    %% ═══ DOMAIN EVENTS ═══
    class AlerteAnnulee {
        <<domain event>>
        +IdAlerte idAlerte
        +DateTime date
    }

    class AlerteDeclenchee {
        <<domain event>>
        +IdAlerte idAlerte
        +DateTime date
    }

    class AidantNotifie {
        <<domain event>>
        +IdAlerte idAlerte
        +IdAidant idAidant
        +NumeroTelephone numero
        +DateTime date
    }

    class CercleEpuise {
        <<domain event>>
        +IdAlerte idAlerte
        +DateTime date
    }

    class AlertePriseEnCharge {
        <<domain event>>
        +IdAlerte idAlerte
        +IdAidant responsable
        +DateTime date
    }

    class AlerteCloturee {
        <<domain event>>
        +IdAlerte idAlerte
        +IdAidant responsable
        +Issue issue
        +DateTime date
    }

    %% ═══ REPOSITORY ═══
    class AlerteRepository {
        <<repository>>
        +save(Alerte)
        +findById(IdAlerte) Alerte
        +findEnCoursNonPrisesEnCharge() List~Alerte~
    }

    %% ═══ FACTORY ═══
    class FabriqueAlerte {
        <<factory>>
        +creer(IdPorteur, Declencheur) Alerte
    }

    %% ═══ DOMAIN SERVICE ═══
    class SurveillanceDesDelais {
        <<domain service>>
        +verifierDelaisVerification()
        +verifierDelaisEscalade()
    }

    %% ─── Composition interne de l'agrégat ───
    Alerte "1" *-- "0..*" Notification : contient
    Alerte *-- CercleAidants : copie figée au signalement
    Alerte *-- Position : capturée une seule fois
    Alerte --> StatutAlerte
    Alerte --> Declencheur
    Alerte --> Issue

    %% ─── Composition des value objects ───
    CercleAidants "1" *-- "1..*" AidantAPrevenir : ordonnés par rang
    AidantAPrevenir --> IdAidant
    AidantAPrevenir --> NumeroTelephone
    Notification --> IdAidant
    Notification --> NumeroTelephone

    %% ─── Domain events publiés ───
    Alerte ..> AlerteAnnulee : publie
    Alerte ..> AlerteDeclenchee : publie
    Alerte ..> AidantNotifie : publie
    Alerte ..> CercleEpuise : publie
    Alerte ..> AlertePriseEnCharge : publie
    Alerte ..> AlerteCloturee : publie

    %% ─── Infrastructure & services ───
    AlerteRepository ..> Alerte : persiste / rehydrate
    FabriqueAlerte ..> Alerte : crée via signaler()
    SurveillanceDesDelais --> AlerteRepository : interroge
```
