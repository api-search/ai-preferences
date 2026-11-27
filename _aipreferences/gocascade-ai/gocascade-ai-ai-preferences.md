---
claim_count: 2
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
    stance: allowed
    text: Cascade AI may produce text, video, photographic, or other type of outputs
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://gocascade.ai/llms.txt
    x-probed: https://gocascade.ai
  train_ai:
    stance: conditional
    text: creating, training and/or improving Cascade’s algorithms, models, and insights provided that Cascade shall pseudonymize or anonymize Customer Inputs and Outputs
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cascade
provenance_date: '2026-11-09'
provider_name: Cascade
provider_slug: gocascade-ai
slug: gocascade-ai-ai-preferences
source_date: '2026-11-09'
source_filename: gocascade-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gocascade.ai/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cascade\naid: gocascade-ai\nurl: https://gocascade.ai/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: creating, training and/or improving Cascade’s algorithms, models, and insights provided that Cascade shall\n    pseudonymize or anonymize Customer Inputs and Outputs\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Cascade AI may produce text, video, photographic, or other type of outputs\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://gocascade.ai/llms.txt\n  x-probed: https://gocascade.ai\n"
source_yaml_url: https://artifacts.apis.io/gocascade-ai/ai-preferences/gocascade-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Cascade's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Enterprise
- Human Resources
- IT
- Automation
- Company
---
