---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 当社提供のインターフェース以外の方法で本サービスへのアクセスを試みる行為
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Web検索機能を利用する場合、当社は、検索に必要な検索クエリを利用者のインプットから抽出し、Brave Software, Inc.が提供するBrave Search APIに送信します。
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.preferred.jp
  train_ai:
    stance: conditional
    text: 本サービス、新サービス又はAIモデルの開発若しくは改善の目的で、閲覧又は利用する場合があります。
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Preferred Networks
provenance_date: '2026-11-10'
provider_name: Preferred Networks
provider_slug: preferred-networks
slug: preferred-networks-ai-preferences
source_date: '2026-11-10'
source_filename: preferred-networks-ai-preferences.yml
source_heading: AI Preferences
source_page: https://plamo.preferredai.jp/info/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Preferred Networks\naid: preferred-networks\nurl: https://plamo.preferredai.jp/info/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: 本サービス、新サービス又はAIモデルの開発若しくは改善の目的で、閲覧又は利用する場合があります。\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Web検索機能を利用する場合、当社は、検索に必要な検索クエリを利用者のインプットから抽出し、Brave Software, Inc.が提供するBrave Search APIに送信します。\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 当社提供のインターフェース以外の方法で本サービスへのアクセスを試みる行為\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n\
  \  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.preferred.jp\n"
source_yaml_url: https://artifacts.apis.io/preferred-networks/ai-preferences/preferred-networks-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Preferred Networks's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- LLM
- Generative AI
- Inference
- Foundation Models
- Japan
- Semiconductors
- Supercomputing
- Translation
- MCP
---
