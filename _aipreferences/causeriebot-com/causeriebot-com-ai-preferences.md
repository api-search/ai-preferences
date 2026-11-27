---
api_specs:
- filename: causeriebot-com-chatbots-api-openapi.yml
  format: yaml
  label: Causerie Chatbots API
  slug: causeriebot-com-chatbots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/causeriebot-com/openapi/causeriebot-com-chatbots-api-openapi.yml
- filename: causeriebot-com-conversations-api-openapi.yml
  format: yaml
  label: Causerie Conversations API
  slug: causeriebot-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/causeriebot-com/openapi/causeriebot-com-conversations-api-openapi.yml
- filename: causeriebot-com-leads-api-openapi.yml
  format: yaml
  label: Causerie Leads API
  slug: causeriebot-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/causeriebot-com/openapi/causeriebot-com-leads-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automatiser l'accès à la plateforme par des robots ou scripts non autorisés
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Le contenu des conversations est transmis à ces fournisseurs pour générer les réponses.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://causeriebot.com/llms.txt
    x-probed: https://causeriebot.com
  train_ai:
    stance: prohibited
    text: pour traiter ce contenu dans le seul but de fournir le Service
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Causerie
provenance_date: '2026-11-09'
provider_name: Causerie
provider_slug: causeriebot-com
slug: causeriebot-com-ai-preferences
source_date: '2026-11-09'
source_filename: causeriebot-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://dashboard.causeriebot.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Causerie\naid: causeriebot-com\nurl: https://dashboard.causeriebot.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: pour traiter ce contenu dans le seul but de fournir le Service\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Le contenu des conversations est transmis à ces fournisseurs pour générer les réponses.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Automatiser l'accès à la plateforme par des robots ou scripts non autorisés\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://causeriebot.com/llms.txt\n  x-probed: https://causeriebot.com\n"
source_yaml_url: https://artifacts.apis.io/causeriebot-com/ai-preferences/causeriebot-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Causerie's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Chatbots
- Customer Service
- Lead Qualification
- French
---
