# eWeJee 3.0.0 (bêta) : journal des changements

Mode d'emploi : [documentation de la version 3](v3.md).

## Ce qui change

- **Connexion sur la page d'eWeLink.** Votre mot de passe n'est plus demandé par le plugin. Vous pouvez utiliser l'application partagée ou la vôtre.
- **Plus de Node.js.** Le programme qui dialogue avec eWeLink est réécrit en Python.
- **Mode réseau local réécrit.** Les appareils sont trouvés tout seuls, avec retour automatique au cloud si besoin.
- **Plus d'appareils reconnus.** 84 types connus, dont 14 avec de nouvelles commandes. Les autres valeurs simples deviennent des commandes d'information cachées.
- **Appareils en lecture seule.** Une option empêche tout ordre vers les appareils de votre choix.
- **Messages plus clairs** quand la session expire, quand le quota est dépassé ou quand eWeLink refuse l'application.
- **Sécurité renforcée** des échanges entre le plugin et Jeedom.

## Corrections

- La page des appareils pouvait charger sans fin.
- La synchronisation d'une ampoule B1 pouvait échouer.
- Le RF Bridge est reconnu quel que soit le nom de son modèle.
- Compatibilité avec PHP 8.
- Le programme ne s'arrête plus si internet est coupé au démarrage.

## Mise à jour depuis la version 2

Jeedom 4.2 au minimum. Vos équipements, commandes et scénarios sont conservés. Il faut relancer les dépendances et reconnecter votre compte : suivez [ces étapes](v3.md#passer-de-la-version-2-à-la-version-3).
