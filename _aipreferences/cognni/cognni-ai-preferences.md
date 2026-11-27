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
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.cognni.com
  train_ai:
    stance: prohibited
    text: data extraction, or data mining of the Content on the Site
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cognni
provenance_date: '2026-11-09'
provider_name: Cognni
provider_slug: cognni
slug: cognni-ai-preferences
source_date: '2026-11-09'
source_filename: cognni-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cognni.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cognni\naid: cognni\nurl: https://www.cognni.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: data extraction, or data mining of the Content on the Site\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.cognni.com\n"
source_yaml_url: https://artifacts.apis.io/cognni/ai-preferences/cognni-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Cognni's own page on 2026-11-09.
synthetic: false
tags:
- Knowledge Management
- Generative AI
- Enterprise Software
- Collaboration
- Insights
---
