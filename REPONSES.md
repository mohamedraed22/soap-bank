# REPONSES – TP SOA / SOAP avec Java (Spring-WS)

## 1. Contexte général du TP

Ce TP a pour objectif de comprendre et mettre en pratique les services web SOAP en suivant l’approche **contract-first**.  
Cette approche consiste à définir en premier lieu le **contrat XML (XSD)**, à partir duquel sont générés automatiquement le **WSDL** et les classes Java utilisées côté serveur.

Le service SOAP développé simule un système bancaire simple permettant de :
- consulter un compte bancaire,
- déposer un montant,
- et, dans la partie D, ajouter une nouvelle fonctionnalité.

---

## 2. Fonctionnalités existantes (avant la partie D)

Avant l’enrichissement du service, deux opérations SOAP étaient déjà disponibles :

### 2.1 GetAccount
Cette opération permet de consulter les informations d’un compte bancaire à partir de son identifiant :
- identifiant du compte,
- propriétaire,
- solde,
- devise.

Elle est déclenchée via un message SOAP `GetAccountRequest` et retourne un `GetAccountResponse`.

### 2.2 Deposit
Cette opération permet de déposer un montant sur un compte existant.
Elle vérifie :
- que le montant est strictement positif,
- que le compte existe.

En cas de succès, elle retourne le nouveau solde du compte.  
En cas d’erreur (montant invalide ou compte inexistant), un **SOAP Fault** est généré.

---

## 3. Partie D – Ajout d’une nouvelle fonctionnalité (Withdraw)

### 3.1 Fonctionnalité ajoutée

Dans la partie D, nous avons enrichi le service SOAP en ajoutant l’opération **Withdraw**, qui permet d’effectuer un retrait d’un montant depuis un compte bancaire existant.

Cette opération respecte les règles suivantes :
- le montant doit être strictement positif,
- le compte doit exister,
- le solde du compte doit être suffisant.

En cas de succès, le nouveau solde est retourné.  
En cas d’erreur, un SOAP Fault est généré.

---

## 3.2 Mise à jour du contrat (XSD)

Conformément à l’approche **contract-first**, la première étape a consisté à modifier le fichier XSD (`bank.xsd`) afin d’ajouter les nouveaux éléments XML nécessaires.

Deux nouveaux éléments ont été définis :
- `WithdrawRequest` : contient l’identifiant du compte et le montant à retirer.
- `WithdrawResponse` : contient le nouveau solde après retrait.

Les types utilisés sont cohérents avec le reste du contrat, notamment `xsd:decimal` pour la gestion des montants financiers.

Cette modification du contrat permet à Spring-WS de générer automatiquement les classes Java correspondantes (`WithdrawRequest` et `WithdrawResponse`).

---

## 3.3 Implémentation côté serveur

### 3.3.1 Couche Service (BankService)

Une nouvelle méthode `withdraw` a été ajoutée dans la classe `BankService`.  
Cette méthode :
- valide le montant,
- vérifie l’existence du compte,
- vérifie la disponibilité du solde,
- met à jour le solde du compte.

Elle retourne le nouveau solde en cas de succès et lève des exceptions métier en cas d’erreur, lesquelles sont automatiquement converties en SOAP Fault.

### 3.3.2 Couche Endpoint (BankEndpoint)

Une nouvelle méthode annotée avec `@PayloadRoot` a été ajoutée dans `BankEndpoint`.  
Cette méthode est liée à l’élément `WithdrawRequest` du contrat XSD et retourne un `WithdrawResponse`.

L’endpoint assure ainsi la liaison entre le message SOAP reçu et la logique métier définie dans `BankService`.

---

## 3.4 Tests avec Postman

Les tests ont été réalisés à l’aide de Postman en envoyant manuellement des requêtes SOAP vers l’endpoint : http://localhost:8080/ws


### 3.4.1 Test nominal (cas valide)

Une requête SOAP `WithdrawRequest` a été envoyée pour retirer un montant valide depuis un compte existant.  
La réponse obtenue contient un `WithdrawResponse` avec le nouveau solde mis à jour.

### 3.4.2 Test d’erreur (SOAP Fault)

Un test d’erreur a été effectué en tentant de retirer un montant supérieur au solde disponible.  
Le service a correctement retourné un **SOAP Fault**, démontrant la gestion des erreurs métier.

Les captures d’écran de ces tests sont fournies dans les livrables.

---

## 4. Fichiers modifiés

Les fichiers suivants ont été modifiés ou enrichis dans le cadre de la partie D :

- `src/main/resources/xsd/bank.xsd`
- `BankEndpoint.java`
- `BankService.java`

---

## 5. Conclusion

L’ajout de l’opération **Withdraw** a permis de consolider la compréhension de l’approche **contract-first** et du fonctionnement des services SOAP avec Spring-WS.  
Le contrat XSD constitue le point central du service, garantissant la cohérence entre les messages échangés, le WSDL généré et l’implémentation Java.

Les tests réalisés avec Postman confirment le bon fonctionnement du service, aussi bien pour les cas nominaux que pour les cas d’erreur via les SOAP Faults.

