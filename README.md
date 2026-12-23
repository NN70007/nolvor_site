# nolvor.com

Copie de nidervoice.com au nom NOLVOR (23/12/2026). Les deux sites fonctionnent en parallèle et partagent la même administration :

- **Espace d'administration** (`/espace/`) : même script Apps Script et même feuille Google que nidervoice.com (`espace/config.js`). Le code du serveur reste uniquement dans `NN70007/nidervoice_site` ; ce dépôt ne le contient pas et ne le publie jamais.
- **Licences et dictée** (`/licence/`, `/dictee/`) : mêmes données que nidervoice.com, lues dans `…/domains/nidervoice.com/nidervoice_licences` et `nidervoice_dictee` (même compte Hostinger). Si ces dossiers sont inaccessibles, les pages s'arrêtent : aucune base séparée n'est créée.
- **Ne pas renommer** : `nidervoice-cle`, `nidervoice-blocs`, `nidervoice-blocs-v1` (clés de chiffrement des données existantes), `nidervoice.exe`, les adresses `@nidervoice.com`.
- Kits PDF : `python3 espace/dev/kits-pdf.py`.
