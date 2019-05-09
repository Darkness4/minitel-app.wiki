# Minitel postmortem: Proliant et Debian incompatibilités 2018-12-14

Status: final<br>
Owners: Marc NGUYEN

## Summary

Description: Le ventilateur ne semble pas tourner quand le Proliant est sur Debian Stretch, engendrant un crash violent sur le Proliant.<br>
Component: Proliant OS<br>
Date/time: 2018-12-14 01:00<br>
Duration: 6 hours<br>
User impact: Minitel

## Timeline (all times in PST/PDT)

### 2018-12-14

00:00 - Proliant down. **&lt;START OF THE OPERATIONS&gt;**<br>
01:00 - Installation de Debian Stretch<br>
02:00 - Installation des composants Docker, DHCP, etc.<br>
03:00 - Crash soudain.  **&lt;START OF OUTAGE&gt;**<br>
04:00 - Installation via UNetbootin, sans succès.<br>
05:00 - Installation de Ubuntu LTS 18.04. **&lt;END OF OUTAGE&gt;**<br>
06:00 - Installation des composants Docker, DHCP, etc., utilisation d'un proxy HTTP pour bypass la censure.<br>
08:30 - DHCP Pseudo-opérationnel.<br>

## Impact

Shutdown continue et soudain du Proliant.
Ventilateur qui ne "souffle" pas.

## Root causes

Le kernel de Debian ne semble pas supporter le hardware du proliant.

## Lessons learned

### What worked

Installation de Ubuntu LTS 18.04.

### What didn't work

Ignorer.
UNetbootin, c'est de la merde.

## Action items

### Prevention

Pratiquement impossible à prévoir, il fallait tester pour savoir.
Mais, un OS maintenu pas la communauté comme Ubuntu ou CentOS est plus fiable que prendre un OS qui est "meilleure".

### Detection

Pratiquement impossible à détecter, il fallait tester pour savoir.

### Mitigation

Pour mitiger les dégâts, il fallait suivre la voie royale.

### Process

Meilleure organization, et ajout de postmortems.

### Fixes

Installation de Ubuntu LTS 18.04.
