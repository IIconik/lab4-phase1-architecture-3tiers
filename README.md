# Lab 4 — Architecture 3-tiers

> Déploiement d'une infrastructure haute disponibilité avec ALB et Auto Scaling Group.
> Quatrième lab de la **Phase 1 — AWS Fondamentaux**.

[![AWS](https://img.shields.io/badge/AWS-ALB%20%2B%20ASG-FF9900?logo=amazonaws&logoColor=white)]()
[![Status](https://img.shields.io/badge/Status-Validated-3FB950)]()

---

## 🎯 Objectif

Déployer une architecture web hautement disponible avec un Load Balancer qui distribue le trafic sur plusieurs instances EC2 gérées par un Auto Scaling Group.

## 🏗️ Architecture déployée

```
Internet
    ↓
ALB (alb-lab-phase1) — Internet-facing, 2 AZ
    ↓
Target Group (tg-lab-phase1) — Health check sur /
    ↓
Auto Scaling Group (asd-lab-phase1)
├── EC2 nginx (subnet-public-1a, eu-west-3a)
└── EC2 nginx (subnet-public-1b, eu-west-3b)
```

## 🔒 Security Groups en cascade

| SG | Autorise |
|----|----------|
| sg-alb-lab-phase1 | Port 80 depuis 0.0.0.0/0 |
| sg-ec2-lab-phase1 | Port 80 depuis sg-alb-lab-phase1 uniquement |
| sg-rds-lab-phase1 | Port 3306 depuis sg-ec2-lab-phase1 uniquement |

## ⚙️ Launch Template (lt-lab-phase1)

```bash
#!/bin/bash
dnf update -y
dnf install nginx -y
systemctl start nginx
systemctl enable nginx
echo "<h1>Serveur $(hostname)</h1>" > /usr/share/nginx/html/index.html
```

## 📄 Procédure

📄 **[Lab4_Phase1_Architecture_3tiers.pdf](./Lab4_Phase1_Architecture_3tiers.pdf)**

## ✅ Validation

- [x] 3 Security Groups en cascade créés
- [x] ALB Internet-facing sur 2 subnets publics
- [x] Target Group avec health checks
- [x] Launch Template avec nginx en User Data
- [x] ASG avec 2 instances min dans 2 AZ
- [x] Accès via DNS ALB : Welcome to nginx!
- [x] Test résilience : instance terminée → ASG relance automatiquement → site reste accessible

## 🔍 Erreurs rencontrées

| Erreur | Solution |
|--------|----------|
| AMI Ubuntu nécessite souscription Marketplace | Utiliser Amazon Linux 2023 |
| Instances sans IP publique | Activer Auto-assign public IP dans Launch Template v2 |
| ASG ne lance pas d'instances | Passer Desired à 0 puis à 2 pour forcer le lancement |
| Instances unhealthy (502) | Security Group EC2 n'avait pas de règle SSH pour debug |

## 🎓 Compétences mises en pratique

- Application Load Balancer (listeners, target groups, health checks)
- Auto Scaling Group (desired/min/max capacity, self-healing)
- Launch Template (User Data, Auto-assign IP)
- Security Groups en cascade (ALB → EC2 → RDS)
- Test de résilience (panne simulée, remplacement automatique)
- Architecture haute disponibilité multi-AZ

---

**Parcours :** BTS SIO SISR → Bachelor ESGI Cloud/Réseaux → Mastère
**Objectif :** Cloud Infrastructure / Platform Engineer
