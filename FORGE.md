# Dépôt canonique : la forge homa

Ce dépôt vit dans la forge Forgejo du tenant homa « forge » (`amogado/notion_mcp`).
GitHub (`github.com/amogado/notion_mcp`) en recevra `main` par miroir push : ne rien y pousser
directement, le miroir écraserait la branche.

`main` est protégée côté serveur (spec 143) : pas de push direct, fusion sur approbation
du compte `auditeur` au SHA de tête.

Dernier passage du banc de protection : 20261207T140319Z (commit-1).
