# Minitel postmortem: Gateway ARP Poisoning 2019-02-26

Status: {draft|final}<br>
Owners: {who drove the incident resolution}

## Summary

Description: L'IP de la passerelle est volée.<br>
Component: Réseau de la Résidence<br>
Date/time: 2019-02-26 22:00<br>
Duration: 10 days<br>
User impact: Résidence

## Timeline (all times in PST/PDT)

### 2019-02-26

22:00 - L'addresse MAC de la passerelle est 70-18-8b-1a-8e-c7, ce qui ne correspond pas à 00:0D:B4:10:99:E1. **&lt;START OF OUTAGE&gt;** <br>
22:05 - Situation normale.

### 2019-02-27

00:20 - L'addresse MAC de la passerelle est 70-18-8b-1a-8e-c7.<br>
11:00 - Solution VLAN, NAT envisagé.

### 2019-03-02

12:38 - L'addresse MAC de la passerelle est 70-18-8b-1a-8e-c7.

### 2019-03-03

12:38 - Solution VLAN en difficulté, solution NAT en dernier recours.

### 1900-03-08

12:00 - Changement d'IP du réseau : 10.163.0.0/16 **&lt;END OF OUTAGE&gt;**

## Impact

Pas Internet et impossible de chercher le causeur de troubles.

## Root causes

Docker: L'IP de bridge0 de Docker a par défaut 172.17.0.1 volant ainsi l'IP de la passerelle.

Router: Certains routeurs prend 172.17.0.1, parce que ses responsables savent pas gérer un router.

## Lessons learned

### What worked

Changement d'IP et NAT.

### Where we got lucky

Le causeur de trouble est pas non stop connecté.

### What didn't work

Unifi: Version pas à jour, interface incompable.

Switch: Manque de maîtrise et de monitoring.

## Action items

{each item here should have an owner}

### Prevention

Unifi: Mis à jour.

Switch: Monitoring.

Changement d'IP. Réunion 

### Detection

Unifi: Mis à jour.

Switch: Projet Monitoring.

### Mitigation

Meilleure organisation, mis à jour de tout les systèmes. Meilleure communication.

### Process

Bitschy pls, halp, and fast.

### Fixes

Changement d'IP du réseau.
