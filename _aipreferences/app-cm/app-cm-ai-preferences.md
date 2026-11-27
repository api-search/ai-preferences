---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 自動装置などを使って本サービス上のあらゆるコンテンツ（利用者のプロフィールや写真を含みますが、これに限定されません）を巡回、収集、キャッシングしたり、これにアクセスしたりする行為
  agent_onboarding:
    stance: prohibited
    text: 当社が認めていない方法で本サービス用のアカウントを作成する行為（自動装置、スクリプト、ボット、スパイダー、クローラーまたはスクレイパーを使う方法が含まれますが、これに限定されません）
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
    x-probed: https://app-cm.co.jp
  train_ai:
    stance: allowed
    text: developing, evaluating, testing, improving, or supporting machine learning, artificial intelligence, analytics, recommendation, and other technologies, products, or services of App-CM Inc. or third parties
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: App-CM
provenance_date: '2026-11-09'
provider_name: App-CM
provider_slug: app-cm
slug: app-cm-ai-preferences
source_date: '2026-11-09'
source_filename: app-cm-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.app-cm.co.jp/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: App-CM\naid: app-cm\nurl: https://www.app-cm.co.jp/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: developing, evaluating, testing, improving, or supporting machine learning, artificial intelligence, analytics,\n    recommendation, and other technologies, products, or services of App-CM Inc. or third parties\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: 当社が認めていない方法で本サービス用のアカウントを作成する行為（自動装置、スクリプト、ボット、スパイダー、クローラーまたはスクレイパーを使う方法が含まれますが、これに限定されません）\nagent_actions:\n  stance: prohibited\n  text:\
  \ 自動装置などを使って本サービス上のあらゆるコンテンツ（利用者のプロフィールや写真を含みますが、これに限定されません）を巡回、収集、キャッシングしたり、これにアクセスしたりする行為\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://app-cm.co.jp\n"
source_yaml_url: https://artifacts.apis.io/app-cm/ai-preferences/app-cm-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from App-CM's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Advertising
- Video Advertising
- AdTech
- Mobile
- Consumer App
- Platform
- Japan
---
