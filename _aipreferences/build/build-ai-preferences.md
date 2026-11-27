---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, crawl, or systematically extract data or outputs from the Platform by automated means
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://build.inc/llms.txt
    x-probed: https://www.build.inc
  train_ai:
    stance: conditional
    text: Build will not use Client Data or Client-specific outputs to train AI models without the Client's prior written consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Build
provenance_date: '2026-11-09'
provider_name: Build
provider_slug: build
slug: build-ai-preferences
source_date: '2026-11-09'
source_filename: build-ai-preferences.yml
source_heading: AI Preferences
source_page: https://build.inc/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Build\naid: build\nurl: https://build.inc/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Build will not use Client Data or Client-specific outputs to train AI models without the Client's prior\n    written consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, crawl, or systematically extract data or outputs from the Platform by automated means\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://build.inc/llms.txt\n  x-probed: https://www.build.inc\n"
source_yaml_url: https://artifacts.apis.io/build/ai-preferences/build-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Build's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Business Applications
- Artificial Intelligence
- AI Agents
- Real Estate
- Commercial Real Estate
- Infrastructure
- Construction
- ESG
- Due Diligence
---
