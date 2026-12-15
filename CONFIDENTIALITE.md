# Confidentialité

EWE Pop est conçu pour garder vos données sur votre ordinateur.

## Ce qu'EWE Pop ne fait pas

- Pas de compte à créer, pas de serveur EWE Pop.
- Aucune télémétrie, aucune statistique d'usage, aucun traceur, aucune publicité.
- Aucun classement entre personnes : la progression reste sur votre ordinateur.
- Aucune frappe n'est enregistrée, le presse-papiers n'est jamais lu, l'écran n'est jamais capturé.

## Qui EWE Pop contacte

| Destinataire | Quand | Ce qui part |
| --- | --- | --- |
| **L'agent que vous avez relié**, à l'adresse que vous avez donnée | Quand vous lui écrivez, et de temps en temps pour ses tâches prévues et ses fichiers | Vos messages, les fichiers que vous joignez, et ce que vous avez accepté d'envoyer |
| **Ce dépôt GitHub** | Au lancement puis toutes les 6 heures, si les mises à jour sont activées | Une simple demande du numéro de la dernière version, sans donnée personnelle |
| **huggingface.co** | Une seule fois, quand vous cliquez sur « Télécharger » dans « Réglages › Pop › Voix » | Une simple demande du modèle de reconnaissance de la voix, sans donnée personnelle |
| **OpenAI** | Seulement si vous avez choisi la reconnaissance par OpenAI, à chaque message dicté | L'audio de ce message, avec votre clé OpenAI |

Rien d'autre. Vers l'agent, EWE Pop n'accepte que HTTPS, ou HTTP vers votre ordinateur ou votre réseau privé ; il le vérifie à chaque connexion.

## La voix

Quand vous dictez un message, le son du micro reste en mémoire le temps d'être transcrit, puis disparaît : il n'est jamais écrit sur le disque. Par défaut, la transcription se fait sur votre ordinateur, avec un modèle téléchargé depuis huggingface.co uniquement quand vous le demandez. L'audio ne part chez OpenAI que si vous choisissez ce moteur dans les réglages, avec votre propre clé.

## Ce qu'EWE Pop regarde sur votre ordinateur

Tout cela est réglable dans « Réglages », groupe « Assistance », et rien n'en sort :

- le programme au premier plan et sa famille (navigateur, traitement de texte…), les changements de fenêtre ;
- l'activité et l'inactivité, le verrouillage, la sortie de veille ;
- le fait qu'un son joue et le fait qu'une copie a eu lieu, jamais ce qui a été copié ;
- la position et la taille des fenêtres, pour marcher sur leur bord, jamais leur contenu.

Désactivés au départ : le titre des fenêtres, le titre de ce qui joue (sous Windows seulement), l'écoute de quelques raccourcis clavier, et la lecture du texte d'une fenêtre. Sur macOS, ces options demandent chacune une autorisation du système (Enregistrement de l'écran pour le seul titre des fenêtres, Surveillance de l'entrée, Accessibilité), que vous pouvez retirer à tout moment dans Réglages Système › Confidentialité et sécurité. Cette dernière ne se fait que sur un geste de votre part, pour un programme que vous avez autorisé par son nom ; le texte lu vous est montré avant tout envoi. Les gestionnaires de mots de passe, les fenêtres de navigation privée et les champs de mot de passe ne sont jamais lus.

Quand EWE Pop propose une aide, la demande à l'agent est rédigée et montrée : rien ne part avant que vous choisissiez « Envoyer ».

## Où sont vos données

| Quoi | Où |
| --- | --- |
| Réglages, conversations, progression, nouvelles de l'agent | Windows : `%APPDATA%\works.ewe.ework\` · macOS : `~/Library/Application Support/works.ewe.ework/` |
| Clé de l'agent, mot de passe du service de fichiers | Gestionnaire d'identification de Windows · trousseau de macOS |

La clé n'apparaît dans aucun fichier ni dans le journal de connexion. Pour tout effacer, désinstallez EWE Pop puis supprimez le dossier ci-dessus ; la clé se retire avant, depuis « Réglages », groupe « Agent », bouton « Retirer ».

## Mises à jour

Les mises à jour sont signées. EWE Pop vérifie cette signature avant toute installation et refuse une mise à jour qui ne la porte pas. Vous choisissez dans les réglages entre mises à jour automatiques et manuelles. Les installeurs Windows et macOS sont compilés uniquement par GitHub Actions.

## Cartes à partager

Les cartes de statistiques et leur code QR sont dessinés sur votre ordinateur. Elles n'en sortent que si vous les copiez ou les enregistrez vous-même.
