---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: accesses the Services through any third-party AI tool, agent, or integration not authorized by OnePay (except as expressly authorized by OnePay under Section 11 of these Terms);
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: The execution of any transaction proposed or prepared by an AI-Powered Feature shall require your express consent before such transaction is executed
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.onepay.com/llms.txt
    x-probed: https://www.onepay.com
  train_ai:
    stance: allowed
    text: OnePay may monitor, review, and analyze AI Content and related usage for quality, safety, abuse prevention, security, training, evaluation, and improvement of AI-Powered Features
  train_genai:
    stance: allowed
    text: You grant OnePay and its affiliates and service providers a perpetual, worldwide, irrevocable, royalty-free, sublicensable license to host, store, reproduce, modify, create derivative works from, use, distribute, and otherwise exploit your AI Content in accordance with these Terms and our Privacy Policy, including, without limitation, to operate, secure, evaluate, improve, train, and develop AI-Powered Features
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: One
provenance_date: '2026-11-10'
provider_name: One
provider_slug: one
slug: one-ai-preferences
source_date: '2026-11-10'
source_filename: one-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.onepay.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: One\naid: one\nurl: https://www.onepay.com/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: OnePay may monitor, review, and analyze AI Content and related usage for quality, safety, abuse prevention,\n    security, training, evaluation, and improvement of AI-Powered Features\ntrain_genai:\n  stance: allowed\n  text: You grant OnePay and its affiliates and service providers a perpetual, worldwide, irrevocable, royalty-free,\n    sublicensable license to host, store, reproduce, modify, create derivative works from, use, distribute, and\n    otherwise\
  \ exploit your AI Content in accordance with these Terms and our Privacy Policy, including, without\n    limitation, to operate, secure, evaluate, improve, train, and develop AI-Powered Features\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: accesses the Services through any third-party AI tool, agent, or integration not authorized by OnePay (except\n    as expressly authorized by OnePay under Section 11 of these Terms);\nagent_purchases:\n  stance: conditional\n  text: The execution of any transaction proposed or prepared by an AI-Powered Feature shall require your express\n    consent before such transaction is executed\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.onepay.com/llms.txt\n  x-probed: https://www.onepay.com\n"
source_yaml_url: https://artifacts.apis.io/one/ai-preferences/one-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from One's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Banking
- Payments
- Consumer Finance
- Neobank
- Investing
- Cryptocurrency
---
