---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Automatically or programmatically extract data or Output (defined below).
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
    x-probed: https://openai.com
  train_ai:
    stance: conditional
    text: If you do not want us to use your Content to train our models, you can opt out by following the instructions in this article
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ChatGPT Atlas
provenance_date: '2026-11-09'
provider_name: ChatGPT Atlas
provider_slug: atlas-openai
slug: atlas-openai-ai-preferences
source_date: '2026-11-09'
source_filename: atlas-openai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://openai.com/policies/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ChatGPT Atlas\naid: atlas-openai\nurl: https://openai.com/policies/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: If you do not want us to use your Content to train our models, you can opt out by following the instructions\n    in this article\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Automatically or programmatically extract data or Output (defined below).\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://openai.com\n"
source_yaml_url: https://artifacts.apis.io/atlas-openai/ai-preferences/atlas-openai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from ChatGPT Atlas's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Browser
- Consumer
- Agents
- Chromium
- ChatGPT
- OpenAI
---
