# nolvor.com

Site de NOLVOR.

- **Espace d'administration** (`/espace/`) : script Apps Script et feuille Google privée (`espace/config.js`). Le code du serveur n'est pas dans ce dépôt.
- **Licences et dictée** (`/licence/`, `/dictee/`) : les données sont rangées hors du site, dans le dossier de données d'origine du compte Hostinger (chemins dans `licence/lib/config.php` et `dictee/lib/base.php`). Si ce dossier est inaccessible, les pages s'arrêtent : aucune base séparée n'est créée.
- **Ne pas renommer** les libellés de chiffrement dans `dictee/app/moteur.js` et `dictee/app/blocs.js` : ils servent à relire les données déjà chiffrées.
- Kits PDF : `python3 espace/dev/kits-pdf.py`.
