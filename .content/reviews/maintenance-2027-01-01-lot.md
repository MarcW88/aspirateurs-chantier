# Audit maintenance — 2027-01-01

Checkout `main` `a80399010e4113f7873d08d3908f776c9f9990f3`. Les PR ouvertes #44, #45 et #46 ont été examinées et leurs lots exclus ; #5 est un chantier de gate, non un lot de pages. Le lot suivant de la rotation a été audité avec les workflows existants en mode `AUDIT`.

## Décisions

| URL | Workflow | Décision | Valeur à préserver / limites |
|---|---|---|---|
| /comparatifs/aspirateur-professionnel/ | comparison | KEEP | Arbitrage professionnel ; aucun classement déduit d’une seule spec. |
| /guides/entretien-aspirateur-chantier/ | guide | KEEP | Procédure d’entretien ; ne pas transformer en garantie de sécurité. |
| /marques/nilfisk/ | brand | KEEP | Écosystème de marque ; certifications non extrapolées. |
| /modeles/karcher-nt-30-1-tact/ | model (audit_only) | KEEP | Fiche conservée ; toute correction nécessite décision humaine et migration renderer. |
| /usages/aspirateur-scie/ | usage | KEEP | Job de sciage ; silice et poussières dangereuses restent qualifiées. |
| /comparatifs/meilleur-aspirateur-de-chantier/ | comparison | KEEP | Décision conditionnelle, pas de podium absolu. |
| /guides/filtre-hepa-aspirateur/ | guide | KEEP | HEPA distinct de classe H de l’aspirateur complet. |
| /marques/parkside/ | brand | KEEP | Variantes et disponibilité séparées ; pas de claim de sécurité. |
| /modeles/karcher-wd2/ | model (audit_only) | KEEP | Aucun changement automatique de page modèle ou de renderer. |
| /usages/aspirateur-ponceuse/ | usage | KEEP | Contexte de ponçage et poussières ; aucune aptitude amiante/silice inférée. |

## Preuves et limites

Lecture réelle des HTML, canonical et robots ; absence de données GSC, essais physiques et mesures propriétaires signalée comme `UNKNOWN`. Les classes L/M/H, HEPA, ACD, ATEX, silice et amiante ne sont pas déduites d’un débit, d’une puissance, d’un filtre ou d’un nom commercial. Les variantes, compatibilités et états de disponibilité nécessitent une source fabricant datée avant toute modification. Aucun changement éditorial n’a donc été justifié.

`record` est exécuté avant toute modification. Aucun content-workflow, génération, run-evidence v2 ou PUBLISH_REVIEW n’est appelé pour ces décisions KEEP ; les deux pages modèles restent strictement audit_only.
