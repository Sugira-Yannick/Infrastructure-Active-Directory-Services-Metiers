![Infrastructure Active Directory et services métiers](https://repository-images.githubusercontent.com/1159480635/384718e1-c9ca-4959-a4d9-aa846933ffb0)

# Active Directory et services métiers

Socle d'identité de la refonte Ouzbek Global : annuaire, DNS interne, autorité de certification, serveur de fichiers et stratégies de groupe sur un contrôleur Windows Server 2025.

**Rapport en ligne :** https://sugira-yannick.github.io/Infrastructure-Active-Directory-Services-Metiers/

## Périmètre

```text
ZONE SRV  172.16.11.0/27
  └── SRV-PDC  172.16.11.1   Windows Server 2025
        AD DS · DNS · AD CS (PKI) · serveur de fichiers
ZONE LAN  172.16.10.0/24
  └── postes du domaine
```

![Architecture réseau](Images/ARCHITECTURE_R%C3%89SEAU_SIMPLIFIE.png)

## Ce qui est en place

| Brique | Choix | Pourquoi |
|---|---|---|
| Annuaire | AD DS, OU par service | délégation fine, GPO ciblées |
| Groupes | modèle AGDLP (`GG_*` globaux, `DL_*` domaine local) | droits portés par les groupes, jamais par les comptes |
| DNS | zones intégrées AD | réplication sécurisée, mises à jour dynamiques authentifiées |
| PKI | AD CS, autorité racine interne | HTTPS sur les services internes sans certificat auto-signé |
| Fichiers | partages par service, NTFS via groupes `DL_*` | séparation stricte des données métiers |
| GPO | mots de passe 12 caractères, verrouillage après 15 min, déploiement du certificat racine, audit des connexions | alignement ANSSI, traçabilité RGPD |

Alternatives étudiées puis écartées : Samba 4 et FreeIPA. Les raisons sont détaillées dans le rapport, section 3.2.

## Validation

| | |
|---|---|
| ![Structure AD](Images/AD_Structure_Complete.png) | ![Groupes](Images/Groupes.png) |
| Arborescence des OU | Groupes AGDLP |
| ![Zones DNS](Images/DNS_Zones.png) | ![HTTPS](Images/HTTPS_CadenasVert.png) |
| Zones DNS | Certificat émis par la PKI interne |

## Contenu du dépôt

```text
index.html   rapport d'architecture et de sécurisation
Images/      captures des consoles AD, DNS, GPO, partages
```

Fait partie de la [refonte du SI Ouzbek Global](https://github.com/Sugira-Yannick/REFONTE-ET-SECURISATION-DU-SYSTEME-D-INFORMATION).

## Licence

Documentation sous licence [CC BY-NC-SA 4.0](LICENSE).
