---
description: Scanne les quatre plateformes, applique les six règles, puis Jeff contrôle
argument-hint: [pumpfun, robinhood, fomo ou hyperliquid]
---

Lance un scan. Plateforme demandée : $ARGUMENTS (vide = toutes).

1. **Le scan.** Lance `python outils/marche.py` suivi de la plateforme demandée s'il y en a une (sur Mac : `python3`). Le script applique déjà cinq règles et écrit `terminal.html`.
2. **Le point.** Affiche une ligne par plateforme : nombre de jetons lus, nombre gardés. Si une plateforme a une `erreur`, dis-le simplement et continue.
3. **Le choix.** Prends au maximum UN jeton par plateforme dans `a_etudier` : celui qui a le plus de volume. Sur Hyperliquid, les contrats très connus (BTC, ETH, SOL) sont acceptés.
4. **Jeff.** Donne ces jetons à l'agent `jeff` avec tous leurs chiffres. Sa réponse est finale.
5. **Le rapport.** Écris `journal/AAAA-MM-JJ_HHMM.md` (heure locale) et affiche-le :

```
# Terminal de nuit · <date heure>
## <nombre> jetons lus · <nombre> refusés par les règles · <nombre> validés par Jeff
| Plateforme | Jeton | Verdict de Jeff | Pourquoi |
|---|---|---|---|
| Pump.fun | ... | À ÉTUDIER ou REFUSÉ | ... |
| Robinhood | ... | ... | ... |
| FOMO | ... | ... | ... |
| Hyperliquid | ... | ... | ... |
## Les refus qui apprennent quelque chose
- <trois refus des règles, avec le chiffre>
## Ce que les anciens scans disent
- <seulement si memoire.jetons_revus est supérieur à 0 : la médiane des gardés et des refusés ; sous 30 jetons, ajoute « trop peu pour conclure »>
## Le piège du moment
- ...
Analyse automatique, pas un conseil. C'est toi qui décides.
```

N'envoie jamais d'ordre, ne te connecte à aucune plateforme, ne demande aucune clé.
