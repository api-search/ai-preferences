---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Abuse the service by submitting excessive or automated requests intended to degrade performance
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
    aipref_header: true
    content_signals: true
    llms_txt_url: https://coderifts.com/llms.txt
    x-probed: https://coderifts.com
  train_ai:
    stance: prohibited
    text: We do not train models on your contract artifacts
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CodeRifts
provenance_date: '2026-11-09'
provider_name: CodeRifts
provider_slug: coderifts
slug: coderifts-ai-preferences
source_date: '2026-11-09'
source_filename: coderifts-ai-preferences.yml
source_heading: AI Preferences
source_page: https://coderifts.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CodeRifts\naid: coderifts\nurl: https://coderifts.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not train models on your contract artifacts\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Abuse the service by submitting excessive or automated requests intended to degrade performance\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: true\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://coderifts.com/llms.txt\n  x-probed: https://coderifts.com\n"
source_yaml_url: https://artifacts.apis.io/coderifts/ai-preferences/coderifts-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from CodeRifts's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Verification
- Compliance
- Platform
---
