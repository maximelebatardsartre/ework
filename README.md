<p align="center">
  <img src="assets/banner.svg" alt="EWE Pop, le compagnon de bureau de votre agent" width="100%">
</p>

<p align="center">
  <a href="https://github.com/maximelebatardsartre/ework/releases/latest"><img alt="Télécharger pour Windows" src="https://img.shields.io/badge/T%C3%A9l%C3%A9charger-Windows-E600BF?style=for-the-badge&logo=windows&logoColor=white"></a>
  &nbsp;
  <a href="https://github.com/maximelebatardsartre/ework/releases/latest"><img alt="Télécharger pour macOS (bêta)" src="https://img.shields.io/badge/T%C3%A9l%C3%A9charger-macOS%20(b%C3%AAta)-E600BF?style=for-the-badge&logo=apple&logoColor=white"></a>
</p>

<p align="center">
  <a href="https://github.com/maximelebatardsartre/ework/releases/latest"><img alt="Dernière version" src="https://img.shields.io/github/v/release/maximelebatardsartre/ework?style=flat-square&label=version&color=131D22"></a>
  <img alt="Gratuit" src="https://img.shields.io/badge/prix-gratuit-82FFE4?style=flat-square">
  <img alt="Aucune télémétrie" src="https://img.shields.io/badge/t%C3%A9l%C3%A9m%C3%A9trie-aucune-82FFE4?style=flat-square">
  <a href="LICENCE-UTILISATION.md"><img alt="Licence propriétaire" src="https://img.shields.io/badge/licence-propri%C3%A9taire-131D22?style=flat-square"></a>
</p>

<p align="center"><a href="https://maximelebatardsartre.github.io/ework/"><b>Découvrir EWE Pop en animation sur son site</b></a></p>

<p align="center"><b>Français</b> · <a href="README.en.md">English</a> · <a href="README.ar.md">العربية</a></p>

---

**EWE Pop** (anciennement Ework) est un compagnon de bureau pour Windows et macOS (en bêta). C'est le visage de votre agent d'intelligence artificielle : on lui parle, on lui confie des missions et on le voit travailler, sans terminal.

Pop est le cœur du logo EWE, dessiné et animé entièrement en code. Il marche sur le bord de vos fenêtres, saute de l'une à l'autre, suit l'heure de la journée, réagit à la souris, et se fait discret dès qu'une application passe en plein écran.

Vous avez un Stream Deck ? [**EWE Controller**](https://maximelebatardsartre.github.io/ewe-controller/), gratuit, met vos agents et Pop sur vos touches. Il marche seul, et se relie à EWE Pop d'un appui (Réglages › Appareils).

## Sommaire

- [Ce que fait EWE Pop](#ce-que-fait-ewe-pop)
- [Installer EWE Pop](#installer-ewe-pop)
- [Relier votre agent](#relier-votre-agent)
- [Mises à jour](#mises-à-jour)
- [Vérifier le fichier téléchargé](#vérifier-le-fichier-téléchargé)
- [Signaler un problème](#signaler-un-problème)
- [Confidentialité](#confidentialité)
- [Licence](#licence)

## Ce que fait EWE Pop

| | |
| --- | --- |
| **Il montre ce que fait l'agent** | Il écoute, réfléchit, rédige, cherche, lit, range, envoie, analyse, exécute, patiente… 84 animations, avec élan, respiration, clignements et un regard qui suit la souris. |
| **Une bulle au-dessus de lui** | Un clic sur Pop : vous écrivez une mission, la réponse s'y écrit, une ligne dit ce que fait l'agent. Vous approuvez ou refusez ce qu'il demande, vous l'arrêtez. Raccourci : `Alt + Maj + Espace`. |
| **Une fenêtre complète** | Sept rubriques : Conversation, Activité, Missions, Fichiers, Progression, Apparence, Réglages. Les conversations sont gardées sur votre ordinateur. |
| **Vos agents de code** | Il lance Claude Code, Codex, Gemini CLI, Antigravity, GitHub Copilot ou Cursor sur votre ordinateur, et suit ceux qui travaillent dans vos éditeurs. S'il n'en trouve pas un, il le cherche et vérifie qu'il répond. |
| **Parlez-lui** | Maintenez `Alt + Maj + V` ou cliquez sur le micro : Pop vous écoute, et le texte part à l'agent. Reconnaissance sur votre ordinateur (Whisper), en français, anglais et arabe ; l'audio n'en sort pas. |
| **En trois langues** | Français, anglais et arabe (de droite à gauche). Il suit la langue de votre ordinateur, ou celle choisie dans Réglages. |
| **Il vous ressemble** | Couleur, yeux, bouche, couvre-chef, lunettes, col, lueur, nom : chacun fait le sien. |
| **Il vit avec vous** | Salut le matin, café, déjeuner, bâillements le soir, sommeil la nuit. Il réagit à une copie, à un fichier qu'on lui tend, à la musique, à votre retour. |
| **Il propose son aide** | Quand une aide paraît utile, une petite carte la propose. Rien ne part vers l'agent sans votre accord. Désactivable. |
| **Progression sobre** | Facultative et désactivée au départ : niveaux, rangs, badges, une carte à partager. Aucun classement entre personnes. |
| **Discret au travail** | Il se cache en plein écran, aux heures calmes, quand un programme choisi tourne, ou une heure sur demande. |

## Installer EWE Pop

Il vous faut un agent : un serveur [Hermes](https://github.com/NousResearch/hermes-agent) (sur votre ordinateur, votre réseau ou un serveur), un agent de code installé sur l'ordinateur (Claude Code, Codex, Gemini CLI, Antigravity…), ou simplement la clé API d'un modèle (Claude, ChatGPT, Gemini, Mistral, OpenRouter, ou un modèle local avec Ollama ou LM Studio).

| | Windows | macOS (bêta) |
| --- | --- | --- |
| **Système** | Windows 10 ou 11, 64 bits | macOS 11 Big Sur ou plus récent, Apple Silicon ou Intel |
| **Fichier** | `EWE.Pop_x.y.z_x64-setup.exe` | `EWE.Pop_x.y.z_universal.dmg` |
| **Droits administrateur** | Non | Non |

### Sur Windows

1. Ouvrez la [dernière version](https://github.com/maximelebatardsartre/ework/releases/latest) et, dans « Assets », téléchargez **`EWE.Pop_x.y.z_x64-setup.exe`**.
2. Lancez-le. L'installation se fait pour votre seul compte Windows.
3. Pop apparaît sur le bord de votre écran, et son icône près de l'horloge.

> [!NOTE]
> **« Windows a protégé votre ordinateur »** : l'installeur n'a pas de certificat de signature de code payant. Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**. Vous pouvez d'abord [vérifier le fichier](#vérifier-le-fichier-téléchargé).

Pour désinstaller : Paramètres › Applications › EWE Pop › Désinstaller.

### Sur Mac (bêta)

> [!IMPORTANT]
> **La version Mac est en bêta.** Elle a toutes les fonctions de la version Windows, mais elle n'a pas encore été essayée sur assez de Mac. Si quelque chose ne va pas, signalez-le depuis EWE Pop (**Réglages › Signaler un problème**) ou par mail à contact@ewe.works, avec un objet qui commence par `[EWORK-BUG]` : précisez votre version de macOS et votre type de Mac (Apple Silicon ou Intel).

1. Ouvrez la [dernière version](https://github.com/maximelebatardsartre/ework/releases/latest) et, dans « Assets », téléchargez **`EWE.Pop_x.y.z_universal.dmg`**.
2. Ouvrez-le et glissez **EWE Pop** dans le dossier **Applications**.
3. Lancez EWE Pop depuis Applications. Il apparaît sur votre écran, et son icône dans la barre des menus (pas dans le Dock).

> [!IMPORTANT]
> **Premier lancement** : EWE Pop n'est pas encore notarié par Apple, donc macOS le bloque une première fois (« EWE Pop ne peut pas être ouvert… »). Cliquez sur **OK**, puis ouvrez **Réglages Système › Confidentialité et sécurité**, descendez jusqu'au message sur EWE Pop et cliquez sur **Ouvrir quand même**. Confirmez avec votre mot de passe : ce ne sera plus demandé.
>
> Si macOS dit que l'application est « endommagée », c'est la même protection : dans le Terminal, lancez `xattr -cr "/Applications/EWE Pop.app"`, puis ouvrez EWE Pop normalement.

Pour désinstaller : glissez EWE Pop d'Applications vers la Corbeille.

#### Les autorisations de macOS

EWE Pop fonctionne sans aucune autorisation : le personnage, la bulle, l'agent, le bord des fenêtres, le plein écran. Trois options de l'assistance, désactivées au départ, demandent un accord que macOS vous propose la première fois :

| Option d'EWE Pop | Autorisation macOS | Ce qu'EWE Pop en fait |
| --- | --- | --- |
| Le titre des fenêtres | **Enregistrement de l'écran** | Lire le **titre** de la fenêtre au premier plan. Aucune image de l'écran n'est prise. |
| L'écoute des raccourcis | **Surveillance de l'entrée** | Reconnaître sept raccourcis (Cmd+C, V, X, Z, S, Cmd+Tab, capture d'écran). Toute autre touche est ignorée sur-le-champ. |
| La lecture d'une fenêtre | **Accessibilité** | Lire le texte d'une fenêtre, seulement sur votre geste et pour un programme autorisé. Jamais un champ de mot de passe. |

Ces accords se donnent ou se retirent dans **Réglages Système › Confidentialité et sécurité**. Sur Mac, EWE Pop sait qu'un son joue, mais pas le titre du morceau.

## Relier votre agent

1. Clic droit sur Pop, **Relier un agent**.
2. Collez ce que vous avez, puis **Connecter** :
   - l'adresse de l'agent, sous n'importe quelle forme (`192.168.1.20`, `agent.mondomaine.fr`, `https://…/v1`) ;
   - ou un bloc qui contient l'adresse et la clé (les lignes de son fichier `.env`, par exemple).
3. Ni adresse ni clé sous la main ? **Demander à mon agent** copie une consigne à coller dans la conversation de votre agent : il répond par un bloc à coller dans EWE Pop.

Pour un agent de code ou un modèle par clé API : **Réglages › Agents › Ajouter un agent**, ou **Modèles par clé API**. Si un agent de code ne se connecte pas, sa fiche propose de le chercher sur l'ordinateur, de choisir son programme, d'ouvrir sa page d'installation ou de vous y connecter dans un terminal.

La clé est rangée dans le trousseau du système (gestionnaire d'identification de Windows, trousseau de macOS) et n'est jamais affichée. EWE Pop accepte HTTPS partout, et HTTP seulement vers votre ordinateur ou votre réseau privé.

<details>
<summary><b>Préparer l'agent à la main</b></summary>

Sur la machine de l'agent, dans `~/.hermes/.env` :

```
API_SERVER_ENABLED=true
API_SERVER_KEY=une-longue-cle-secrete
```

Puis lancez `hermes gateway` : le serveur écoute sur le port 8642. Pour un serveur distant, passez par un tunnel SSH (`ssh -N -L 8642:127.0.0.1:8642 utilisateur@serveur`, puis l'adresse `http://127.0.0.1:8642`) ou par un proxy inverse en HTTPS.

</details>

## Mises à jour

Dans « Réglages », vous choisissez entre mises à jour **automatiques** ou **manuelles**. EWE Pop vérifie au lancement, puis toutes les six heures, jamais en plein écran. Chaque mise à jour est **signée** : EWE Pop vérifie la signature avant de l'installer et refuse toute mise à jour qui ne la porte pas.

## Vérifier le fichier téléchargé

Les installeurs sont compilés uniquement par GitHub Actions, jamais sur un ordinateur personnel. Pour vérifier que votre fichier est bien celui publié :

1. Téléchargez `SHA256SUMS.txt` dans la même version.
2. Dans le dossier du téléchargement :

   ```powershell
   # Windows, dans PowerShell
   Get-FileHash .\EWE.Pop_x.y.z_x64-setup.exe
   ```

   ```bash
   # macOS, dans le Terminal
   shasum -a 256 EWE.Pop_x.y.z_universal.dmg
   ```

3. L'empreinte affichée doit être identique à celle du fichier.

EWE Pop n'est publié **que** sur cette page. Un installeur trouvé ailleurs n'est pas le nôtre.

## Signaler un problème

Dans EWE Pop, **Réglages › Signaler un problème** (ou « Signaler un problème… » dans le menu de l'icône près de l'horloge) : décrivez ce qui ne va pas et ajoutez vos captures d'écran. EWE Pop prépare le mail pour contact@ewe.works, ouvre votre messagerie et le dossier des pièces jointes. Il n'envoie rien lui-même.

Sans EWE Pop sous la main, écrivez à contact@ewe.works avec un objet de la forme `[EWORK-BUG] v0.3.0 · Windows 11 · ce qui ne va pas`.

## Confidentialité

Pas de compte, pas de télémétrie, pas de publicité. EWE Pop ne contacte que l'agent que vous avez indiqué, et cette page pour les mises à jour. Ce qu'il observe sur votre ordinateur n'en sort pas. Tout le détail : [page de confidentialité](CONFIDENTIALITE.md).

## Licence

EWE Pop est **gratuit**, pour un usage personnel comme professionnel. Il n'est **pas open source** : le code source n'est pas publié, et l'application ne peut être ni revendue, ni redistribuée, ni modifiée, ni décompilée. Son utilisation est régie par la [licence d'utilisation](LICENCE-UTILISATION.md).

EWE Pop, son personnage et ses animations © 2026 eSpri Studio. Tous droits réservés. Le nom et le logo EWE appartiennent à EWE.

<p align="center">
  <sub>Développé par <b>eSpri Studio</b> · Un agent sur mesure pour votre entreprise ? <a href="https://ewe.works">ewe.works</a></sub>
</p>
