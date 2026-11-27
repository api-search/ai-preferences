---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (ix) “crawl,” “scrape,” or “spider” any page, data, or portion of or relating to the Services, whether through use of manual or automated means.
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
    x-probed: https://www.hadrius.com
  train_ai:
    stance: conditional
    text: Hadrius shall not use, aggregate, anonymize, or otherwise process any Inputs or Outputs derived from Customer’s communications data for AI model training.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Hadrius
provenance_date: '2026-11-09'
provider_name: Hadrius
provider_slug: hadrius
slug: hadrius-ai-preferences
source_date: '2026-11-09'
source_filename: hadrius-ai-preferences.yml
source_heading: AI Preferences
source_page: https://app.hadrius.com/docs/Hadrius%20Terms%20of%20Service.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hadrius\naid: hadrius\nurl: https://app.hadrius.com/docs/Hadrius%20Terms%20of%20Service.pdf\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Hadrius shall not use, aggregate, anonymize, or otherwise process any Inputs or Outputs derived from Customer’s\n    communications data for AI model training.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (ix) “crawl,” “scrape,” or “spider” any page, data, or portion of or relating to the Services, whether\
  \ through\n    use of manual or automated means.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.hadrius.com\n"
source_yaml_url: https://artifacts.apis.io/hadrius/ai-preferences/hadrius-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Hadrius's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Compliance
- RegTech
- Financial Services
- SEC
- FINRA
- Governance
- Risk and Compliance
---
