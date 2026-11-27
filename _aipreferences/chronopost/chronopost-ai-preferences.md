---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Utiliser, directement ou indirectement, tout système automatisé (robots, scripts, "scrapers" ou programmes similaires) pour accéder aux Services du Site, se connecter à un Compte Client ou extraire des données du Site sans une autorisation écrite et préalable de notre part.
  agent_onboarding:
    stance: prohibited
    text: Créer des Comptes Clients de manière automatisée.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Chronopost met à disposition des utilisateurs des connecteurs applicatifs via le protocole MCP (Model Context Protocol), permettant d'interroger ses systèmes d’information depuis des plateformes tierces d'intelligence artificielle, notamment ChatGPT
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.chronopost.fr
  train_ai:
    stance: prohibited
    text: Extraire ou utiliser le contenu du Site pour créer ou améliorer des bases de données ou des modèles d'intelligence artificielle (IA), y compris, mais sans s'y limiter, l'apprentissage automatique (Machine Learning).
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Chronopost
provenance_date: '2026-11-09'
provider_name: Chronopost
provider_slug: chronopost
slug: chronopost-ai-preferences
source_date: '2026-11-09'
source_filename: chronopost-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.chronopost.fr/fr/conditions-generales-utilisation
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chronopost\naid: chronopost\nurl: https://www.chronopost.fr/fr/conditions-generales-utilisation\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Extraire ou utiliser le contenu du Site pour créer ou améliorer des bases de données ou des modèles d'intelligence\n    artificielle (IA), y compris, mais sans s'y limiter, l'apprentissage automatique (Machine Learning).\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Chronopost met à disposition des utilisateurs des connecteurs applicatifs via le protocole MCP (Model Context\n    Protocol), permettant d'interroger\
  \ ses systèmes d’information depuis des plateformes tierces d'intelligence\n    artificielle, notamment ChatGPT\nagent_onboarding:\n  stance: prohibited\n  text: Créer des Comptes Clients de manière automatisée.\nagent_actions:\n  stance: conditional\n  text: Utiliser, directement ou indirectement, tout système automatisé (robots, scripts, \"scrapers\" ou programmes\n    similaires) pour accéder aux Services du Site, se connecter à un Compte Client ou extraire des données du Site\n    sans une autorisation écrite et préalable de notre part.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.chronopost.fr\n"
source_yaml_url: https://artifacts.apis.io/chronopost/ai-preferences/chronopost-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Chronopost's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Shipping
- Logistics
- Parcel Delivery
- Express Courier
- SOAP
- Tracking
- France
---
