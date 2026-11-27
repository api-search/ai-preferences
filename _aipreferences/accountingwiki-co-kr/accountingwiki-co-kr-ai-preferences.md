---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 운영자의 사전 동의 없이 콘텐츠를 대량으로 수집(크롤링)·복제·재배포하거나 상업적 목적으로 이용할 수 없습니다.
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
    llms_txt_url: https://accountingwiki.co.kr/llms.txt
    x-probed: https://accountingwiki.co.kr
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
name: AccountingWiki
provenance_date: '2026-11-09'
provider_name: AccountingWiki
provider_slug: accountingwiki-co-kr
slug: accountingwiki-co-kr-ai-preferences
source_date: '2026-11-09'
source_filename: accountingwiki-co-kr-ai-preferences.yml
source_heading: AI Preferences
source_page: https://accountingwiki.co.kr/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AccountingWiki\naid: accountingwiki-co-kr\nurl: https://accountingwiki.co.kr/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 운영자의 사전 동의 없이 콘텐츠를 대량으로 수집(크롤링)·복제·재배포하거나 상업적 목적으로 이용할 수 없습니다.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://accountingwiki.co.kr/llms.txt\n  x-probed: https://accountingwiki.co.kr\n"
source_yaml_url: https://artifacts.apis.io/accountingwiki-co-kr/ai-preferences/accountingwiki-co-kr-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AccountingWiki's own page on 2026-11-09.
synthetic: false
tags:
- Accounting
- Finance
- Knowledge Base
- Open Source
- South Korea
---
