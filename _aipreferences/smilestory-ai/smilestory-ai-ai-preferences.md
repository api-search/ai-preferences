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
    stance: conditional
    text: 에이전트 처리에 이용되는 외부 AI 모델에는 해당 데이터가 모델 학습에 사용되지 않는 조건(no-training)에서만 데이터가 전달됩니다.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://smilestory.ai/llms.txt
    x-probed: https://smilestory.ai
  train_ai:
    stance: prohibited
    text: 회사는 이용자의 외부 계정 데이터를 광고 목적으로 사용하거나, 일반화된 AI/머신러닝 모델의 학습·개발에 사용하지 않습니다.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: smilestory-ai
provenance_date: '2026-11-10'
provider_name: smilestory-ai
provider_slug: smilestory-ai
slug: smilestory-ai-ai-preferences
source_date: '2026-11-10'
source_filename: smilestory-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://smilestory.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: smilestory-ai\naid: smilestory-ai\nurl: https://smilestory.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 회사는 이용자의 외부 계정 데이터를 광고 목적으로 사용하거나, 일반화된 AI/머신러닝 모델의 학습·개발에 사용하지 않습니다.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 에이전트 처리에 이용되는 외부 AI 모델에는 해당 데이터가 모델 학습에 사용되지 않는 조건(no-training)에서만 데이터가 전달됩니다.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n \
  \ llms_txt_url: https://smilestory.ai/llms.txt\n  x-probed: https://smilestory.ai\n"
source_yaml_url: https://artifacts.apis.io/smilestory-ai/ai-preferences/smilestory-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from smilestory-ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Storytelling
- Korean
- Platform
---
