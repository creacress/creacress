<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/creacress/creacress/main/assets/header-dark.svg">
  <img src="https://raw.githubusercontent.com/creacress/creacress/main/assets/header-light.svg" width="100%" alt="Alexis Cresson, chef de projet automatisation et Data Engineer">
</picture>

Je construis des robots, des pipelines de données et des outils IA pour les équipes qui ressaisissent encore à la main, dans des logiciels sans API ni import en masse. Je suis chef de projet automatisation dans un grand groupe de services, et j'ai fondé [WCT Systems](https://wct-systems.fr). J'ai aussi créé [Dojoya](https://dojoya.fr), une boutique de vêtements inspirés du kendo, des dessins au code du site.

[Réalisations](https://wct-systems.fr/realisations) · [LinkedIn](https://www.linkedin.com/in/alexis-cresson/) · [alexis@webcresson.com](mailto:alexis@webcresson.com)

## De 10 minutes à 4,5 secondes par contrat

Des milliers de contrats à corriger, un logiciel de gestion qui n'accepte que la saisie écran par écran. J'ai conçu une console qui contrôle le fichier d'entrée, lance plusieurs robots en parallèle et tient un statut et un journal pour chaque contrat. En cas d'échec, seuls les contrats concernés sont rejoués.

| Campagne | À la main | Avec les robots |
| :-- | --: | --: |
| 300 contrats | 50 h | 23 min |
| 3 000 contrats | 500 h | 3 h 45 |
| 3 500 contrats | 583 h | 4 h 20 |

`Python` `FastAPI` `WebSocket` `Playwright`

[Lire l'étude complète](https://wct-systems.fr/realisations/mise-en-qualite-contrats). Le code est privé, l'organisation est anonymisée et les volumes sont arrondis.

## Code à parcourir

**[France en chiffres](https://github.com/creacress/dashboard-datagouv-delinquence)**<br>
Délinquance, revenus et couleur politique croisés sur 101 départements et 34 920 communes, à partir des fichiers ouverts de data.gouv.fr. Un script télécharge et consolide les sources, l'interface les restitue en cartes et graphiques.<br>
`TypeScript` `Next.js` `D3` `Open data`

**[AA-YOLO, mon fork](https://github.com/creacress/AA-YOLO)**<br>
Reprise du code de recherche d'[AMIAD-Research](https://github.com/AMIAD-Research/AA-YOLO) sur la détection de petites cibles infrarouges : correction d'un conflit CPU/GPU, stabilité numérique, refactorisation des têtes de détection, tests, CI et image Docker.<br>
`Python` `PyTorch` `pytest` `Docker`

**[GTD Visualizer](https://github.com/creacress/GTD-IA)**<br>
Exploration de la Global Terrorism Database par carte, frise chronologique et recherche, complétée par des flux d'actualité (GDELT, RSS).<br>
`TypeScript` `Next.js` `SQLite` `Leaflet`

**[Finance](https://github.com/creacress/Finance)**<br>
Deux modèles, LSTM et MLP dense, entraînés sur le cours de l'action Safran et comparés côte à côte dans une application de bureau.<br>
`Python` `TensorFlow` `Flask` `Electron`

## Outils

| Domaine | Outils |
| :-- | :-- |
| **Automatisation** | Playwright, Selenium, n8n |
| **Data** | Python, SQL, Pandas, Spark, Airflow, KNIME, Power BI |
| **IA** | API Claude, Claude Code, Transformers, LangChain, Ollama, LightGBM, MLflow |
| **Web** | TypeScript, Next.js, FastAPI, Flask, Tailwind CSS |
| **Infrastructure** | Docker, GitHub Actions, PostgreSQL, SQLite, Vercel |

Une tâche répétitive dans un logiciel sans API ? [Écrivez-moi](mailto:alexis@webcresson.com).
