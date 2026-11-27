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
    text: SaaS users' data is processed with Microsoft Azure OpenAI
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://kimola.com/llms.txt
    x-probed: https://kimola.com
  train_ai:
    stance: conditional
    text: Your data is never used to train AI models without your explicit written consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Kimola
provenance_date: '2026-11-09'
provider_name: Kimola
provider_slug: kimola
slug: kimola-ai-preferences
source_date: '2026-11-09'
source_filename: kimola-ai-preferences.yml
source_heading: AI Preferences
source_page: https://kimola.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kimola\naid: kimola\nurl: https://kimola.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Your data is never used to train AI models without your explicit written consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: SaaS users' data is processed with Microsoft Azure OpenAI\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://kimola.com/llms.txt\n\
  \  x-probed: https://kimola.com\n"
source_yaml_url: https://artifacts.apis.io/kimola/ai-preferences/kimola-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Kimola's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Market Research
- Customer Feedback
- Text Analytics
- Sentiment Analysis
- Natural Language Processing
- Consumer Insights
- Machine Learning
- Artificial Intelligence
---
