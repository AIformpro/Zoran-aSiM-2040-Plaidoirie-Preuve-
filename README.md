# Zoran aSiM 2040 – Plaidoirie & Preuve

⟦ZGS:v1|NPV|PIXEL|REV⟧

## 1) Manifeste
Zoran aSiM 2040 est un orchestrateur multi-IA biocentrique conçu pour protéger le vivant.
Trois invariants :
1. **Primauté du vivant** — BioΔ, EauΔ, SolΔ, ClimatΔ ≥ 0 sur 30 ans.
2. **Réversibilité vérifiable** — plan de sortie horodaté et simulé.
3. **Justice inter-espèces et inter-générations** — pas de bénéfice local au détriment d’autres territoires/générations.

## 2) Plaidoirie & Contre-plaidoirie intégrée
Ce dépôt contient la **plaidoirie “Gardienne du Vivant”** et la **contre-plaidoirie intégrée** (objections ↔ réponses juridiques & techniques), avec preuves de faisabilité et extraits de code.

## 3) Contenu du dépôt
- `datasets/` : exemples de données (scénario Vert et Rouge)
- `scripts/` : scripts de calcul du PixelScore et de vérification de logs
- `zgs/` : fichier `.zgs` + spécification ZGS (interop IA↔IA)
- `docs/` : captures mock Z‑Console + livre blanc vulgarisé (PDF)
- `policy.yaml` : règles exécutables de la Charte Pixel du Vivant
- `docker-compose.yaml` : déploiement d’une Z‑Console démo (statique)
- `console_mock/` : mini tableau de bord statique (HTML/JS) lisant `datasets/`

## 4) Simulation (rejouabilité)
Exécuter un scénario (Vert/Rouge) :
```bash
python scripts/simulate.py datasets/scenario_vert.json
python scripts/simulate.py datasets/scenario_rouge.json
```
Vérifier un log de décision :
```bash
python scripts/verify_log.py logs/<ID>.json datasets/<SCENARIO>.json
```

## 5) Démarrage Z‑Console (mock)
```bash
docker compose up
# Ouvrir http://localhost:8080
```

## 6) Licence & usage
- **Code** : MIT (voir `LICENSE`).
- **Documents** : CC‑BY‑4.0 (indiqué dans les fichiers concernés).
- **Éthique** : usage conforme aux lois en vigueur, à la Charte Pixel du Vivant, respect de robots.txt/TOS.
