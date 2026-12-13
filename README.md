# Application multi-stack sur AWS : Terraform + Ansible + Docker

Infrastructure AWS complète créée avec **Terraform**, puis configurée et déployée avec **Ansible** : une application de vote composée de 5 services (Python, Node.js, .NET, Redis, PostgreSQL), conteneurisés avec **Docker** et répartis sur 3 tiers réseau isolés.

> Projet 1 du bootcamp DevOps & Cloud Computing - Ironhack (2026)

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2_|_VPC-FF9900?logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

## Architecture

```mermaid
flowchart TB
    U[Utilisateur] --> IGW[Internet Gateway]
    subgraph VPC[VPC AWS]
        subgraph PUB[Sous-réseau public]
            FE[EC2 frontend<br/>NGINX + vote + result]
            NAT[NAT Gateway]
        end
        subgraph APP[Sous-réseau privé - application]
            BE[EC2 backend<br/>Redis + worker]
        end
        subgraph DB[Sous-réseau privé - données]
            PG[EC2 database<br/>PostgreSQL]
        end
    end
    IGW --> FE
    FE --> BE --> PG
    BE --> NAT
    PG --> NAT
```

## Ce que j'ai mis en place

**Réseau et infrastructure (Terraform)**
- VPC avec **3 niveaux de sous-réseaux** : public, privé applicatif, privé base de données
- Internet Gateway, **NAT Gateway** avec IP élastique, tables de routage dédiées
- 3 instances EC2 (frontend, backend, database) et une **paire de clés** SSH
- **Security groups** par tier : chaque couche n'accepte que le trafic de la couche précédente
- **State distant** sur S3 (versionné, chiffré, accès public bloqué) avec **verrouillage DynamoDB**, créé par un module `bootstrap` séparé

**Configuration et déploiement (Ansible)**
- Rôles : `common`, `docker`, `frontend` (NGINX, vote, result), `backend` (Redis, worker), `database` (PostgreSQL)
- Accès aux instances privées par rebond SSH (**ProxyJump**) via l'instance publique
- Secrets protégés avec **Ansible Vault**

**Application (Docker)**
- Un Dockerfile par service, `docker-compose.yml` pour l'exécution locale
- Scripts de **healthcheck** pour Redis et PostgreSQL

## Structure

```
.
├── terraform/
│   ├── bootstrap/   # Bucket S3 + table DynamoDB pour le state distant
│   └── infra/       # VPC, sous-réseaux, routes, NAT, SG, EC2, outputs
├── ansible/
│   ├── inventory/   # Inventaire avec rebond SSH via l'instance publique
│   ├── group_vars/  # Variables + secrets chiffrés (Vault)
│   ├── roles/       # common, docker, frontend, backend, database
│   └── site.yml     # Playbook principal
├── vote/  result/  worker/   # Code et Dockerfiles
├── healthchecks/             # Scripts de vérification Redis / Postgres
└── docker-compose.yml        # Lancement local
```

## Lancer le projet

```bash
# 1. Créer le backend du state (une seule fois)
cd terraform/bootstrap && terraform init && terraform apply

# 2. Créer l'infrastructure
cd ../infra && terraform init && terraform apply

# 3. Configurer les serveurs et déployer l'application
cd ../../ansible && ansible-playbook site.yml --ask-vault-pass
```

Test en local, sans AWS :

```bash
docker compose up
# vote : http://localhost:8080   résultats : http://localhost:8081
```

## Auteur

**Dally Ntolo** - DevOps & Cloud Engineer | Systèmes & Réseaux
[LinkedIn](https://www.linkedin.com/in/dally-ntolo) · [GitHub](https://github.com/dnTmax)

---
*Point de départ : application de démonstration fournie par Ironhack. L'infrastructure, l'automatisation et le déploiement sont mon travail.*
