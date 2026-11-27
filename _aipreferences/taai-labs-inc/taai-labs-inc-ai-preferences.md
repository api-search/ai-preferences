---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, crawl, harvest, or extract Website content using automated means except as permitted by generally accepted search-engine indexing practices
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
    llms_txt_url: null
    x-probed: https://sparkle.security
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sparkle
provenance_date: '2026-11-10'
provider_name: Sparkle
provider_slug: taai-labs-inc
slug: taai-labs-inc-ai-preferences
source_date: '2026-11-10'
source_filename: taai-labs-inc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sparkle.security/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sparkle\naid: taai-labs-inc\nurl: https://www.sparkle.security/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, crawl, harvest, or extract Website content using automated means except as permitted by generally\n    accepted search-engine indexing practices\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://sparkle.security\n"
source_yaml_url: https://artifacts.apis.io/taai-labs-inc/ai-preferences/taai-labs-inc-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Sparkle's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Security
- Application Security
- Artificial Intelligence
- Secure SDLC
- DevSecOps
- Agents
- Vulnerability Management
---
