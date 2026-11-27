---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: access resources programmatically, including, but not limited to, by using automated scripts or "bots", unless access the resource does not require authorisation or access is through the application programming interface (API);
  agent_onboarding:
    stance: conditional
    text: create, or facilitate the creation of, additional registration accounts or other technology for the purpose of accessing, or facilitating third party access to, the Service without permission.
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
    x-probed: https://legalesign.com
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
name: Legalesign
provenance_date: '2026-11-09'
provider_name: Legalesign
provider_slug: legalesign
slug: legalesign-ai-preferences
source_date: '2026-11-09'
source_filename: legalesign-ai-preferences.yml
source_heading: AI Preferences
source_page: https://legalesign.com/opn/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Legalesign\naid: legalesign\nurl: https://legalesign.com/opn/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: create, or facilitate the creation of, additional registration accounts or other technology for the purpose\n    of accessing, or facilitating third party access to, the Service without permission.\nagent_actions:\n  stance: conditional\n  text: access resources programmatically, including, but not limited to, by using automated\
  \ scripts or \"bots\",\n    unless access the resource does not require authorisation or access is through the application programming interface\n    (API);\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://legalesign.com\n"
source_yaml_url: https://artifacts.apis.io/legalesign/ai-preferences/legalesign-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Legalesign's own page on 2026-11-09.
synthetic: false
tags:
- Company
- E-Signature
- Automation
- Document Management
---
