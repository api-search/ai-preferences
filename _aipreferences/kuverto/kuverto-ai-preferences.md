---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://kuverto.com
  train_ai:
    stance: conditional
    text: We do not use your proprietary content for AI model training without consent
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Kuverto
provenance_date: '2026-11-09'
provider_name: Kuverto
provider_slug: kuverto
slug: kuverto-ai-preferences
source_date: '2026-11-09'
source_filename: kuverto-ai-preferences.yml
source_heading: AI Preferences
source_page: https://kuverto.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kuverto\naid: kuverto\nurl: https://kuverto.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We do not use your proprietary content for AI model training without consent\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://kuverto.com\n"
source_yaml_url: https://artifacts.apis.io/kuverto/ai-preferences/kuverto-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Kuverto's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- No-Code
- Platform
- Automation
- Agents
- Integration
---
