---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: d'extraire de manière systématique ou massive les données de la Solution, notamment par voie de scraping
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: la Solution met en œuvre des techniques d'intelligence artificielle et fait appel à des Modèles Tiers exploités par des fournisseurs tiers
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://citead.com/llms.txt
    x-probed: https://citead.com
  train_ai:
    stance: prohibited
    text: TW3 s'interdit d'utiliser les Contenus Client et les Contenus Générés aux fins d'entraîner, de réentraîner ou d'affiner ses propres modèles ou ceux de tiers.
  train_genai:
    stance: prohibited
    text: TW3 s'interdit d'utiliser les Contenus Client et les Contenus Générés aux fins d'entraîner, de réentraîner ou d'affiner ses propres modèles ou ceux de tiers.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Citead
provenance_date: '2026-11-09'
provider_name: Citead
provider_slug: citead-com
slug: citead-com-ai-preferences
source_date: '2026-11-09'
source_filename: citead-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://citead.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Citead\naid: citead-com\nurl: https://citead.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: TW3 s'interdit d'utiliser les Contenus Client et les Contenus Générés aux fins d'entraîner, de réentraîner\n    ou d'affiner ses propres modèles ou ceux de tiers.\ntrain_genai:\n  stance: prohibited\n  text: TW3 s'interdit d'utiliser les Contenus Client et les Contenus Générés aux fins d'entraîner, de réentraîner\n    ou d'affiner ses propres modèles ou ceux de tiers.\nai_use:\n  stance: allowed\n  text: la Solution met en œuvre des techniques d'intelligence artificielle et fait appel\
  \ à des Modèles Tiers exploités\n    par des fournisseurs tiers\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: d'extraire de manière systématique ou massive les données de la Solution, notamment par voie de scraping\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://citead.com/llms.txt\n  x-probed: https://citead.com\n"
source_yaml_url: https://artifacts.apis.io/citead-com/ai-preferences/citead-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Citead's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- SEO
- Content Optimization
- Generative
---
