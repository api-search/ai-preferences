---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (xxiv) attempting to reverse-engineer, scrape or extract LegalOS’s AI training data or proprietary algorithms
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You authorize Company and its third-party providers to process your User Generated Content to provide you with the Al Functions.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.legalos.ai
  train_ai:
    stance: prohibited
    text: Company will not and Company contractually restricts the AI Providers from using User Generated Content for training or otherwise improving such AI Provider’s services for general use.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: LegalOS
provenance_date: '2026-11-09'
provider_name: LegalOS
provider_slug: legalos
slug: legalos-ai-preferences
source_date: '2026-11-09'
source_filename: legalos-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.legalos.ai/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LegalOS\naid: legalos\nurl: https://www.legalos.ai/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Company will not and Company contractually restricts the AI Providers from using User Generated Content\n    for training or otherwise improving such AI Provider’s services for general use.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You authorize Company and its third-party providers to process your User Generated Content to provide you\n    with the Al Functions.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: prohibited\n  text: (xxiv) attempting to reverse-engineer, scrape or extract LegalOS’s AI training data or proprietary algorithms\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.legalos.ai\n"
source_yaml_url: https://artifacts.apis.io/legalos/ai-preferences/legalos-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from LegalOS's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Legal
- Legal Tech
- Immigration
- Artificial Intelligence
- Professional Services
- Visa
- Compliance
---
