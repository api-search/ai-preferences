---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: scrape or harvest content without authorization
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
    x-probed: https://springlabs.com
  train_ai:
    stance: conditional
    text: use Site content to develop competing products or AI models except as expressly authorized
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Spring Labs
provenance_date: '2026-11-10'
provider_name: Spring Labs
provider_slug: spring-labs
slug: spring-labs-ai-preferences
source_date: '2026-11-10'
source_filename: spring-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.springlabs.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Spring Labs\naid: spring-labs\nurl: https://www.springlabs.com/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use Site content to develop competing products or AI models except as expressly authorized\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: scrape or harvest content without authorization\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://springlabs.com\n"
source_yaml_url: https://artifacts.apis.io/spring-labs/ai-preferences/spring-labs-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Spring Labs's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Compliance
- Financial Services
- Banking
- Customer Experience
- Governance Risk Compliance
- Fintech
---
