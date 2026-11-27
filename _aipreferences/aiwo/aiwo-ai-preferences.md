---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use bots, scrapers, or automated means to access or harvest the website
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: VIVA's responses are generated using large language models operated by third-party providers, currently Anthropic (Claude) and OpenAI (GPT).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://aiwo.com/llms.txt
    x-probed: https://aiwo.com
  train_ai:
    stance: prohibited
    text: use the Services to build or train a competing product
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Aiwo
provenance_date: '2026-11-09'
provider_name: Aiwo
provider_slug: aiwo
slug: aiwo-ai-preferences
source_date: '2026-11-09'
source_filename: aiwo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aiwo.com/pages/aiwo-terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aiwo\naid: aiwo\nurl: https://aiwo.com/pages/aiwo-terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Services to build or train a competing product\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: VIVA's responses are generated using large language models operated by third-party providers, currently\n    Anthropic (Claude) and OpenAI (GPT).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use bots, scrapers, or automated means to access or harvest the website\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://aiwo.com/llms.txt\n  x-probed: https://aiwo.com\n"
source_yaml_url: https://artifacts.apis.io/aiwo/ai-preferences/aiwo-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Aiwo's own page on 2026-11-09.
synthetic: false
tags:
- Health
- Longevity
- Wellness
- Diagnostics
- Artificial Intelligence
---
