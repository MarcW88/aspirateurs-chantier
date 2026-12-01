# AUDIT — /modeles/festool-ctl-midi/

- Date : 2026-12-01
- Workflow : model-analysis-workflow, AUDIT ; audit_only phase 1
- Décision : KEEP — confiance élevée
- Valeur à préserver : séparation CTL MIDI I standard/AC/CTM, classe L non confondue avec Bluetooth ou AUTOCLEAN.
- Preuves : Festool confirme pour le CTL MIDI I standard classe L, 3 700 l/min, 24 000 Pa, 15/12,5 L et 11,4 kg ; la version CTL MIDI I AC est une référence distincte avec AUTOCLEAN. Sources officielles consultées le 2026-12-01 : https://www.festool.fr/produits/nouveaux-produits/outils/578309---ctl-midi-i ; https://www.festool.fr/produits/aspirateurs/aspirateurs-compact/578545---ctl-midi-i-ac
- Unknowns : confort, bruit, tenue du filtre et mobilité réelle non testés.
- Blockers : renderer modèle non migré, mais aucune correction factuelle nécessaire.
- Valeur sans affiliation : évite le mélange de références et explique la décision L/M/AC.
- Handoff humain : aucun changement proposé ; page et `_generate_model_overrides.py` inchangés.
