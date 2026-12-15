# Le terminal de nuit

**Un terminal Claude qui surveille quatre plateformes et fait passer six règles à chaque jeton. À la fin, un agent appelé Jeff essaie de tout refuser.** Tu tapes « démarre », et le premier scan part.
Outil gratuit de [@tradingtchaba](https://www.instagram.com/tradingtchaba/).

| Règle | Au départ |
|---|---|
| 1. Liquidité | jamais moins de 40 000 $ en réserve |
| 2. Volume | au moins 10 000 $ échangés dans la dernière heure |
| 3. Acheteurs | moins de 1,5 vente pour 1 achat |
| 4. Pas à la verticale | pas plus de 40 % de hausse en 1 heure, ni 150 % en 6 heures |
| 5. Assez de monde | au moins 30 traders dans l'heure, et un jeton créé il y a plus de 6 heures |
| 6. Aucune alerte | Jeff cherche en ligne les signes d'arnaque |

## 1. Avant de commencer (une seule fois)

**Claude Code**, l'outil d'Anthropic qui fait tourner tout ça. Il demande un abonnement Claude payant (Pro ou plus).

- **Windows** : ouvre PowerShell (menu Démarrer, tape « PowerShell ») et colle cette ligne :
  ```
  irm https://claude.ai/install.ps1 | iex
  ```
- **Mac** : ouvre Terminal et colle cette ligne :
  ```
  curl -fsSL https://claude.ai/install.sh | bash
  ```

**Python 3** : installe-le depuis [python.org/downloads](https://www.python.org/downloads/). Sur Windows, coche **« Add python.exe to PATH »** au début de l'installation.

## 2. Démarrer

1. **Télécharge l'outil** : bouton vert **Code** en haut de cette page, puis **Download ZIP**. Dézippe le dossier où tu veux.
2. **Lance-le** :
   - **Windows** : double-clique sur **DEMARRER** (le fichier `DEMARRER.bat`), dans le dossier.
   - **Mac** : ouvre Terminal, tape `cd ` (avec l'espace), glisse le dossier dans la fenêtre, Entrée. Puis tape `claude "démarre"` et Entrée.
3. **La première fois**, Claude demande si tu fais confiance à ce dossier : réponds oui.

C'est tout. Le terminal lit Pump.fun, Robinhood, FOMO et Hyperliquid, puis Jeff vérifie ce qui reste. Compte deux à quatre minutes.

## 3. Ce que tu peux taper

| Tu tapes | Tu obtiens |
|---|---|
| `/nuit` | un nouveau scan des quatre plateformes |
| `/nuit robinhood` | une seule plateforme |
| `qu'est-ce que tu as appris ?` | le bilan des anciens scans, règle par règle |
| `réserve minimum 100 000` | une règle plus stricte |
| `/loop 1h /nuit` | un scan par heure, tant que la fenêtre reste ouverte |

## Le terminal

À chaque scan, l'outil écrit **`terminal.html`** dans le dossier. Double-clique dessus : il s'ouvre dans ton navigateur, avec une colonne par plateforme. Chaque jeton a cinq petites barres, une par règle calculée : verte si la règle passe, rouge sinon. La sixième règle est vérifiée par l'agent, dans le rapport.

« 5 RÈGLES OK » ne veut pas dire « à acheter ».

## Il apprend de ses scans

Chaque scan est gardé dans `journal/`. Au scan suivant, l'outil relit le prix des jetons déjà vus : ceux qu'il avait gardés, et ceux que chaque règle avait refusés. Tu vois donc quelle règle t'a évité des chutes, et laquelle refuse pour rien.

Il peut alors te **proposer** un réglage, à partir de 30 jetons revus. Il ne change jamais une règle sans ton accord.

## Un souci ?

- **« claude n'est pas reconnu »** : Claude Code n'est pas installé, ou la fenêtre était déjà ouverte pendant l'installation. Refais la partie 1, ferme tout, relance.
- **« Python est introuvable »** : installe Python (partie 1) en cochant « Add python.exe to PATH », puis relance.
- **Windows affiche un avertissement sur `DEMARRER.bat`** : c'est un simple fichier texte, tu peux l'ouvrir avec le Bloc-notes pour le lire. Tu peux aussi t'en passer : dans le dossier, clique dans la barre d'adresse, tape `cmd`, Entrée, puis tape `claude`.
- **Claude demande une autorisation** : il veut lancer `outils/marche.py`, chercher en ligne ou enregistrer un fichier dans ce dossier. Réponds oui.
- **« La source ne répond pas »** : les sources gratuites limitent le nombre de demandes. Attends une minute et relance.
- **Autre chose** : écris ton problème à Claude, tel quel. Il connaît ce dossier.

## À savoir

- Les données viennent de GeckoTerminal et d'Hyperliquid, publiques et gratuites : aucune clé, aucun compte.
- FOMO est une application qui affiche des jetons de plusieurs blockchains et ne publie pas ses données : l'outil lit donc les jetons les plus actifs toutes blockchains confondues. Sur Hyperliquid, la « réserve » est le total des positions ouvertes, et les « acheteurs » viennent du carnet d'ordres.
- Les réglages de départ sont des filtres de bon sens. Rien ne prouve qu'ils font gagner de l'argent.
- L'outil **ne passe aucun ordre** et ne se connecte à aucun portefeuille. Il analyse, tu décides.
- **Ce n'est pas un conseil en investissement, et aucun gain n'est promis.** La plupart de ces jetons finissent à zéro.

## Ce qu'il y a dedans

| Fichier ou dossier | À quoi il sert | Tu y touches ? |
|---|---|---|
| `DEMARRER.bat` | lance l'outil sur Windows, en double-cliquant | oui, pour démarrer |
| `README.md` | cette page | à lire |
| `CLAUDE.md` | les règles que Claude suit dans ce dossier | non |
| `.claude/` | les agents, la commande et les autorisations ([détail](.claude/README.md)) | non |
| `outils/` | lit les données publiques ([détail](outils/README.md)) | non |
| `journal/` | les rapports enregistrés ([détail](journal/README.md)) | à lire |
| `config.exemple.json` | modèle de réglages. Claude crée ton `config.json` au premier démarrage | non |
| `LICENSE` | licence MIT : tu peux modifier et partager | non |

Licence MIT.
