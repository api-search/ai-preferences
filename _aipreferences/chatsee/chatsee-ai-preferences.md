---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access the Platform or SDK through any scraping, crawling, or automated data-mining mechanism except through features ChatSee provides for that purpose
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
    llms_txt_url: https://www.chatsee.ai/llms.txt
    x-probed: https://chatsee.ai
  train_ai:
    stance: conditional
    text: ChatSee will use Your Data to train or fine-tune machine-learning or AI models solely for your own benefit and use, and not to train models for the benefit of other customers or third parties.
  train_genai:
    stance: conditional
    text: ChatSee may in the future use redacted Guardian Traces to train, fine-tune, and improve its systems and models in order to deliver better monitoring, evaluation, and feedback results.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ChatSee
provenance_date: '2026-11-09'
provider_name: ChatSee
provider_slug: chatsee
slug: chatsee-ai-preferences
source_date: '2026-11-09'
source_filename: chatsee-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.chatsee.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ChatSee\naid: chatsee\nurl: https://www.chatsee.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: ChatSee will use Your Data to train or fine-tune machine-learning or AI models solely for your own benefit\n    and use, and not to train models for the benefit of other customers or third parties.\ntrain_genai:\n  stance: conditional\n  text: ChatSee may in the future use redacted Guardian Traces to train, fine-tune, and improve its systems and\n    models in order to deliver better monitoring, evaluation, and feedback results.\nai_use:\n  stance: unstated\n  text: null\n\
  agent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access the Platform or SDK through any scraping, crawling, or automated data-mining mechanism except through\n    features ChatSee provides for that purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.chatsee.ai/llms.txt\n  x-probed: https://chatsee.ai\n"
source_yaml_url: https://artifacts.apis.io/chatsee/ai-preferences/chatsee-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from ChatSee's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Observability
- Enterprise
- Governance
- Monitoring
---
