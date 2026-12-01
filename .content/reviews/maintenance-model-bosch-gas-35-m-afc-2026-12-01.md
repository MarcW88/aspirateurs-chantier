# AUDIT — /modeles/bosch-gas-35-m-afc/

- Date : 2026-12-01
- Workflow : model-analysis-workflow, AUDIT ; audit_only phase 1
- Décision : KEEP — confiance élevée
- Valeur à préserver : comparaison précise avec les variantes L et 55 M, mesures attachées à la turbine, classe M non déduite et absence de faux test.
- Preuves : Bosch confirme classe M, 74 l/s et 254 mbar à la turbine, 35 L brut/23 L net/19,2 L eau, AFC et flexible antistatique. Source officielle consultée le 2026-12-01 : https://www.bosch-professional.com/sa/en/products/gas-35-m-afc-06019C3100
- Unknowns : bruit, vidage, mobilité et maintien du débit en conditions réelles non testés.
- Blockers : renderer modèle non migré, mais aucune correction factuelle nécessaire.
- Valeur sans affiliation : arbitrage classe/capacité/mobilité documenté.
- Handoff humain : aucun changement proposé ; page et `_generate_model_overrides.py` inchangés.
