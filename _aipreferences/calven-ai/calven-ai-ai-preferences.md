---
claim_count: 3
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
    text: The Service generates output using third-party large language models hosted by our subprocessors, listed at trust.calven.ai .
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://calven.ai/llms.txt
    x-probed: https://calven.ai
  train_ai:
    stance: prohibited
    text: Your Content is not used to train AI models.
  train_genai:
    stance: prohibited
    text: Your Content is not used to train AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Calven AI
provenance_date: '2026-11-09'
provider_name: Calven AI
provider_slug: calven-ai
slug: calven-ai-ai-preferences
source_date: '2026-11-09'
source_filename: calven-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://calven.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Calven AI\naid: calven-ai\nurl: https://calven.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Your Content is not used to train AI models.\ntrain_genai:\n  stance: prohibited\n  text: Your Content is not used to train AI models.\nai_use:\n  stance: allowed\n  text: The Service generates output using third-party large language models hosted by our subprocessors, listed\n    at trust.calven.ai .\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://calven.ai/llms.txt\n  x-probed: https://calven.ai\n"
source_yaml_url: https://artifacts.apis.io/calven-ai/ai-preferences/calven-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Calven AI's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Marketing
- Platform
- B2B
- Automation
---
