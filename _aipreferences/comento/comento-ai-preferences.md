---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 코멘토의 허가 없이 자동화된 수단(예, 수집로봇, 스파이더, 스크래퍼)을 이용하여 사용자의 콘텐츠나 정보를 수집하거나 다른 방식을 통해 접근하는 행위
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
    x-probed: https://comento.kr
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Comento
provenance_date: '2026-11-09'
provider_name: Comento
provider_slug: comento
slug: comento-ai-preferences
source_date: '2026-11-09'
source_filename: comento-ai-preferences.yml
source_heading: AI Preferences
source_page: https://comento.kr/agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Comento\naid: comento\nurl: https://comento.kr/agreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 코멘토의 허가 없이 자동화된 수단(예, 수집로봇, 스파이더, 스크래퍼)을 이용하여 사용자의 콘텐츠나 정보를 수집하거나 다른 방식을 통해 접근하는 행위\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://comento.kr\n"
source_yaml_url: https://artifacts.apis.io/comento/ai-preferences/comento-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Comento's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Careers
- Mentoring
- Recruiting
- Education
- Job
- Community
- South Korea
---
