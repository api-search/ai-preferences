---
claim_count: 5
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in automated Site usage or data extraction tools.
  agent_onboarding:
    stance: prohibited
    text: Collect usernames/emails for unsolicited email or create accounts by automated means or with false information.
  agent_purchases:
    stance: prohibited
    text: Use buying/purchasing agents on the Site.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://aiflow.solutions
  train_ai:
    stance: prohibited
    text: We will not use your data to train AI/LLM models; you retain ownership of your input data.
  train_genai:
    stance: prohibited
    text: We will not use your data to train AI/LLM models; you retain ownership of your input data.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: aiFlow
provenance_date: '2026-11-09'
provider_name: aiFlow
provider_slug: aiflow
slug: aiflow-ai-preferences
source_date: '2026-11-09'
source_filename: aiflow-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.veratainsight.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: aiFlow\naid: aiflow\nurl: https://www.veratainsight.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We will not use your data to train AI/LLM models; you retain ownership of your input data.\ntrain_genai:\n  stance: prohibited\n  text: We will not use your data to train AI/LLM models; you retain ownership of your input data.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Collect usernames/emails for unsolicited email or create accounts by automated means or with false information.\nagent_actions:\n  stance: prohibited\n  text: Engage\
  \ in automated Site usage or data extraction tools.\nagent_purchases:\n  stance: prohibited\n  text: Use buying/purchasing agents on the Site.\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aiflow.solutions\n"
source_yaml_url: https://artifacts.apis.io/aiflow/ai-preferences/aiflow-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 5 quoted statements, read from aiFlow's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Executive Search
- Private Equity
- Talent Intelligence
- People Data
- Company Data
- Market Intelligence
- Artificial Intelligence
- Y Combinator
---
