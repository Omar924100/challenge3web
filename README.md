# FlotteTrack — flotte-track (challenge3)

| | |
|---|---|
| **Catégorie** | Web |
| **Difficulté** | Facile |
| **Points** | 150 |
| **Topics** | Enumeration & Brute Force → IDOR → SSRF |
| **Port** | 8003 (`http://localhost:8003`) |
| **Flag** | `UNIALONE{...}` |

## Lancement

```bash
cd /home/omar/ctf/challenge3/flotte-track/ctf
docker compose up -d
```

## Scénario

**Carthage Logistics** opère une flotte de 150 camions pilotée par l'app
**FlotteTrack**. Un audit externe a été mené sur les liaisons internes
(inspection des passerelles de métadonnées) ; le rapport est volontairement
classé « privé ».

**Ton compte de démonstration** : `dispatcher` / `Dispatcher2026`.

L'équipe IT te signale deux choses :
1. « Un compte de service `svc-monitor` a été créé avec un mot de passe faible ;
   l'app ne verrouille aucun compte. La liste d'audit est ici :
   `/static/wordlist.txt`. »
2. « La fiche d'audit 2026 est privée, et les notes de bord des chauffeurs sont
   censées ne sortir de l'infrastructure sous aucun prétexte. »

Objectif : récupérer la **clé flotte** exposée sur la passerelle metadata interne.

## Format du flag

```
UNIALONE{...}
```
# challenge3web
