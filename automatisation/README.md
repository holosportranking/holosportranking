# Automatisation Bluesky

Publication quotidienne sur Bluesky (« Ce jour-là », défi du jour) et hebdomadaire (« Cette semaine », fil « La semaine du sport » le lundi matin),
lancée par `.github/workflows/bluesky.yml`. Les textes viennent de `jour.json`, `semaine.json` et `newsletter.json`,
mis à jour avec le site. Identifiants : secrets `BSKY_HANDLE` et `BSKY_APP_PASSWORD` du dépôt
(mot de passe d'application Bluesky).

Fil de l'édition mensuelle (le 15) : `edition.json`, même format que `newsletter.json` (liste, la plus récente en tête :
`{"id", "publie": "AAAA-MM-JJ", "bsky": [posts du fil, liens au format [texte](url)]}`), publié par
`python3 automatisation/publier.py edition` (workflow lancé à la main : `quoi=edition`). Pas de doublon : le script vérifie
que le premier post n'est pas déjà sur le compte.
