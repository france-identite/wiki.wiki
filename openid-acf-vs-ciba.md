# Authentification OpenId Connect via France Identité

## Objectif 

OpenId Connect est un protocole standard d'authentification s'appuyant sur le standard de délégation d'autorisation OAuth 2.

Il permet à un fournisseur de service d'accéder à des attributs d'identité d'un usager :
- Sans avoir connaissance des crédences d'authentification de l'usager
- Sur consentement éclairé de celui-ci
- Auprès d'un service dépositaire des données, en l'occurence le serveur de France Identité.

## OpenId Connect - authorization code flow

- Spécifications : https://openid.net/specs/openid-connect-core-1_0.html

Flux d'authentification standard d'OpenId Connect, utilisé entre autres par FranceConnect.

```mermaid
sequenceDiagram

    autonumber

    participant ad as France Identité mobile<br>et<br>titre d'identité
    participant cd as Navigateur
    participant client as Service
    participant op as France Identité<br>serveur

    cd ->> client : demande d'authentification<br>via France Identité
    client -->> cd : Requête OpenID<br>redirection web

    cd ->> op : Requête OpenID
    op -->> cd : QR Code / deeplink

    ad ->> cd : scan / deeplink

    ad ->> op : authentification<br>et consentement

    op -->> cd : Réponse OpenID<br>Redirection Web

    cd ->> client : Réponse OpenID

    client ->> op : token et userinfos
    op -->> client : données  

    client -->> cd : confirmation
```

- ✔️ Protocole standard et réputé :  
    - Riche écosystème de bibliothèques de développement ou de produits disponibles compatibles avec ce mode d'authentification
- ❌ Mauvaise expérience utilisateur :
    - Redirections web entre le site du service et celui de France Identité qui alourdissent le parcours usager



## OpenID Connect - client-initiated backchannel authentication (CIBA)

- Spécifications : https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html

### CIBA « classique »

L'authentification OpenID Connect CIBA s'affranchit des redirections web utilisées par l'Authorization Code Flow en faisant transiter la requête et la réponse OpenID directement entre les serveurs du service et du fournisseur d'identité.

L'authentification de l'usager se déroule sur un dispositif dédié, notifié par le fournisseur d'identité. Il s'agit du téléphone mobile muni de l'application France Identité dans notre cas.

```mermaid
sequenceDiagram

    autonumber

    participant ad as France Identité mobile<br>et<br>titre d'identité
    participant cd as Navigateur
    participant client as Service
    participant op as France Identité<br>serveur

    cd ->> client : demande d'authentification<br>via France Identité

    note right of cd : L'usager doit indiquer un élément<br>qui l'identifie sur France Id

    client ->> op : Requête OpenID CIBA

    note right of client : Le service doit fournir l'élément identifiant<br>l'usager 

    op -->> client : identifiant de<br>demande d'authentification

    op ->> ad : notification push

    note over ad, op : flux interdit par contrainte de sécurité sur France Identité

    ad -->> op : authentification<br>et consentement

    op ->> client : Réponse OpenID

    note right of client : Il existe plusieurs modes de notification<br>de la réponse OpenID : <br>- Push depuis France Identité<br>(illustré ici)<br>- Ping depuis France Identité <br>- Polling régulier par le service


    client ->> op : token et userinfos
    op -->> client : données  

    client -->> cd : confirmation
```

- ✔️ Excellente expérience utilisateur :
    - En CIBA, c'est le service qui initie la session d'authentification OpenID directement auprès du fournisseur d'identité, sans nécessiter de redirections web sur le navigateur de l'usager
- ⚠️ Protocole standard récent  
    - [Approuvé par la fondation OpenID en septembre 2021](https://openid.net/2021/09/01/openid-connect-client-initiated-backchannel-authentication-ciba-core-is-now-a-final-specification/)
    - Forte adoption par le secteur bancaire
- ⚠️ Contraintes techniques qui nécessitent des adaptations spécifiques pour l'implémentation du CIBA : 
    - Le serveur France Identité ne peut pas envoyer de « notification push » au téléphone : l'usager doit ouvrir l'application de son propre chef
    - En CIBA, le service doit connaître un élément identifiant l'usager auprès du fournisseur d'identité pour lancer la session d'authentification : 
        - identifiant « pérenne » : N° de téléphone, adresse émail, etc
        - identifiant « temporaire », pour protéger l'anonymat : nonce aléatoire valide pendant la durée de la session d'authentification.


### Proposition d'adaptation 


#### Proposition 1

- Le site du service génère un QR code à scanner par l'application France Identité contenant :
    - L'identifiant de la session web de l'usager à authentifier
    - Le client_id identifiant le fournisseur de service
    - Une URL de callback que le téléphone doit utiliser pour transmettre l'identifiant de l'usager à authentifier

À l'issue du scan du QR Code, le téléphone fournit les informations au site du service permettant de lancer l'authentification CIBA.

```mermaid
sequenceDiagram

    autonumber

    participant ad as France Identité mobile<br>et<br>titre d'identité
    participant cd as Navigateur
    participant client as Service
    participant op as France Identité<br>serveur

    cd ->> client : demande d'authentification<br>via France Identité

    #
    # adaptation CIBA
    #

    note over ad, op : Préambule au CIBA
    client -->> cd : génération d'un QR Code / Deeplink
    note left of client : QR Code à scanner par l'usager<br>contenant : <br> - client_id du service<br> - id. de session de<br>l'usager a authentifier<br> - URL de callback

    ad ->> cd : scan du QR Code / deeplink

    ad ->> op : demande d'un identifiant temporaire unique
    op -->> ad : id. temporaire unique


    note over ad, op : CIBA

    ad ->> client : id. temporaire unique <br>+ id. de session vers l'url de callback
  

    client ->> op : Requête OpenID CIBA avec<br>l'id. temporaire unique<br>identifiant l'usager



    op -->> client : identifiant de<br>demande d'authentification

    client -->> ad : notifie France Identité qu'il faut procéder<br>à l'authentification

    note left of client : le service confirme qu'une session <br>d'authentification est démarrée, <br>indiquant au téléphone de<br>procéder à l'authentification<br>de l'usager


    ad ->> op : authentification<br>et consentement

    op ->> client : Réponse OpenID

    client ->> op : token et userinfos
    op -->> client : données  

    note over ad, op : Fin CIBA

    client -->> cd : confirmation
```
