<p align="center">
  <a href="https://picorca.com/">
    <img src="https://github.com/user-attachments/assets/7bcf4baa-e2eb-4854-87c4-680b5eb02137" alt="Picorca" width="400" />
  </a>
</p>

<p align="center">
  <a href="../README.md" lang="en">English</a> ·
  <a href="README.zh.md" lang="zh">简体中文</a> ·
  <a href="README.zh-TW.md" lang="zh-TW">繁體中文</a> ·
  <strong><a href="README.fr.md" lang="fr">Français</a></strong> ·
  <a href="README.ja.md" lang="ja">日本語</a> ·
  <a href="README.de.md" lang="de">Deutsch</a>
</p>

<p align="center">
  <strong>Un espace de travail privé, en pair à pair, pour vos ressources visuelles et vos collaborations créatives.</strong>
</p>

<p align="center">
  <a href="https://picorca.com/">Site web</a> ·
  <a href="https://github.com/POrcaTeam/Picorca/releases">Télécharger</a> ·
  <a href="https://github.com/POrcaTeam/Picorca/discussions">Communauté</a> ·
  <a href="https://picorca.com/feedback-form">Avis et suggestions</a>
</p>

---

## Présentation

Picorca est une application de bureau qui permet d’organiser et de partager des ressources visuelles, et de collaborer autour d’elles, sans faire d’un service cloud centralisé la source de référence de vos données. Votre projet reste sur votre appareil ; lorsque vous choisissez de collaborer, Picorca utilise un réseau pair à pair pour connecter les participants autorisés et synchroniser le contenu du projet partagé.

L’application s’adresse aux designers, aux équipes créatives et aux utilisateurs de flux de travail assistés par l’IA qui recherchent une bibliothèque d’images facile à parcourir et sous le contrôle de leur équipe. Créez un projet, importez des ressources, classez-les à l’aide de dossiers et d’étiquettes, puis partagez le projet avec les personnes qui doivent y accéder.

Picorca est développé par POrca Team. Nous remercions l’équipe [Iroh](https://github.com/n0-computer/iroh), dont la technologie réseau nous aide à concrétiser notre vision du pair à pair.

## Pourquoi choisir Picorca

| | Ce que cela vous apporte |
| --- | --- |
| **La priorité au stockage local** | Vos projets et vos ressources restent en local : vous gardez le contrôle de l’endroit où votre travail est stocké. |
| **La collaboration en pair à pair** | Partagez directement vos projets avec les collaborateurs autorisés, sans transférer votre bibliothèque vers un dépôt centralisé. |
| **Conçu pour la création visuelle** | Parcourez, recherchez, étiquetez, prévisualisez, modifiez et exportez vos ressources visuelles depuis un seul espace de travail sur ordinateur. |
| **Prêt pour les flux de travail avec l’IA** | Permettez aux clients d’IA d’interagir avec le projet en cours via un serveur MCP local. |

## Fonctionnalités

### Organiser une bibliothèque de ressources qui s’agrandit

- Importez des ressources visuelles en conservant une arborescence de dossiers claire.
- Retrouvez rapidement la bonne ressource grâce aux dossiers, aux étiquettes, aux métadonnées, aux aperçus et à la recherche.
- Consultez les informations des images et les métadonnées liées à l’IA dans l’application.
- Exportez les ressources sélectionnées sur votre disque lorsque vous en avez besoin ailleurs.

### Collaborer tout en gardant le contrôle

- Créez des projets personnels ou partagés selon votre façon de travailler.
- Invitez des collaborateurs à l’aide d’un ticket de partage et synchronisez le contenu du projet en temps réel.
- Profitez de connexions directes entre pairs, avec l’aide d’un relais pour les réseaux complexes.
- Gardez vos identifiants d’accès confidentiels : toute personne disposant d’un ticket de partage peut être en mesure de rejoindre le projet associé.

### Intégrer votre chaîne d’outils créatifs

- Modifiez et gérez vos ressources dans un environnement de bureau dédié.
- Utilisez la traduction multilingue intégrée pour les textes et les contenus sous forme d’images.
- Explorez des ressources visuellement similaires grâce à la recherche sémantique d’images.
- Définissez vos préférences d’exportation et de compression pour mieux gérer le stockage local.

## MCP pour les flux de travail créatifs assistés par l’IA

Picorca intègre un serveur [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) pour permettre à des clients d’IA locaux, comme Codex, d’interagir avec le projet actuellement ouvert dans Picorca. Les ressources générées rejoignent ainsi la même bibliothèque organisée que le reste de votre travail, au lieu de rester dispersées dans des dossiers de téléchargement et des dossiers temporaires.

Lorsque MCP est activé, un client d’IA peut :

- Consulter le projet en cours, les dossiers, les étiquettes, les types de ressources pris en charge et les métadonnées des ressources.
- Rechercher des ressources visuelles, y compris par similarité vectorielle lorsque cette fonction est disponible.
- Importer une ou plusieurs ressources générées dans le projet en cours.
- Créer des dossiers, ajouter des étiquettes et déplacer des ressources pour garder la bibliothèque organisée.
- Lire les aperçus et les métadonnées des ressources pour les utiliser dans les étapes suivantes du travail créatif.

### Connecter un client MCP

1. Ouvrez un projet dans Picorca.
2. Accédez à **Paramètres → Service MCP** (Settings → MCP Service), puis activez **Activer MCP** (Enable MCP).
3. Copiez la **configuration MCP** (MCP Config) générée dans la configuration de votre client MCP.
4. Laissez Picorca ouvert pendant que le client utilise le projet.

Picorca fournit le service MCP uniquement sur votre machine locale, à l’adresse `127.0.0.1`, et exige le jeton Bearer généré. Protégez ce jeton comme un mot de passe et renouvelez-le depuis les paramètres s’il est divulgué. Vous pouvez aussi activer le **mode lecture seule** (Read-only Mode) pour permettre au client de consulter les ressources sans autoriser les importations, l’étiquetage ou les déplacements.

La configuration affichée dans Picorca suit la structure ci-dessous ; utilisez l’URL et le jeton exacts fournis par l’application :

```json
{
  "mcpServers": {
    "picorca": {
      "url": "http://127.0.0.1:<port>/mcp",
      "headers": {
        "Authorization": "Bearer <your-token>"
      }
    }
  }
}
```

## Premiers pas

1. Téléchargez et installez la dernière version depuis [GitHub Releases](https://github.com/POrcaTeam/Picorca/releases).
2. Lancez Picorca et créez un projet, ou ouvrez un projet existant.
3. Faites glisser des fichiers ou des dossiers dans le projet pour les importer.
4. Organisez vos ressources avec des dossiers et des étiquettes, puis partagez un projet lorsque vous êtes prêt à collaborer.

Pour les nouveautés et les guides, rendez-vous sur [picorca.com](https://picorca.com/).

## Plateformes prises en charge

| Plateforme | État |
| --- | --- |
| **macOS 13 (Ventura) ou version ultérieure** | Disponible dès maintenant sur les Mac Intel (x86_64) et Apple Silicon (ARM64). |
| **Windows** | Prévu pour une prochaine version. |
| **Linux** | Non pris en charge actuellement. |

Nous annoncerons la disponibilité de la version Windows sur [GitHub Releases](https://github.com/POrcaTeam/Picorca/releases) et sur le [site web de Picorca](https://picorca.com/). Aucune date de sortie n’a encore été annoncée.

## Communauté et retours

- Besoin d’aide ou envie de partager une idée ? Lancez une conversation sur [GitHub Discussions](https://github.com/POrcaTeam/Picorca/discussions/new?category=help).
- Vous avez trouvé un problème ? Ouvrez une issue clairement décrite, avec les étapes permettant de le reproduire.
- Vous avez une suggestion concernant le produit ? Envoyez-la via le [formulaire de retour](https://picorca.com/feedback-form).
- Aidez à améliorer les traductions sur [Crowdin](https://crowdin.com/project/picorca).

## Feuille de route

Nous continuons d’améliorer la collaboration en pair à pair, l’organisation des ressources, les flux de travail assistés par l’IA et la prise en charge des langues. La prise en charge de Windows est prévue ; le calendrier et le périmètre seront annoncés lorsqu’ils seront définis.

## Note de sécurité

Picorca propose une approche locale et des fonctions pair à pair, mais la sécurité du travail partagé dépend aussi de votre gestion des accès. Les tickets de partage et les jetons MCP donnent accès aux ressources du projet : transmettez-les uniquement par des canaux de confiance et renouvelez les jetons MCP si nécessaire.
