---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use automation software (bots), hacks, modifications (mods) or any other unauthorized third-party software designed to modify the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: When the Services take an Action on a Connected Service on your behalf, including to make a purchase, you agree that (i) our Services are merely facilitating your interactions with such Connected Service
  ai_use:
    stance: conditional
    text: the Services will use AI tools and functionalities to generate responses, data, instructions and other materials based on your Input ("Output") or take actions on your behalf
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://instinct.com
  train_ai:
    stance: conditional
    text: You agree that we may use Materials to develop, provide, maintain and improve the Services and our other products and services, including training AI models, and for any purpose specified in our Privacy Notice, subject to your opt-out rights and Vault materials as outlined below.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Instinct
provenance_date: '2026-11-09'
provider_name: Instinct
provider_slug: instinct
slug: instinct-ai-preferences
source_date: '2026-11-09'
source_filename: instinct-ai-preferences.yml
source_heading: AI Preferences
source_page: https://instinct.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Instinct\naid: instinct\nurl: https://instinct.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: You agree that we may use Materials to develop, provide, maintain and improve the Services and our other\n    products and services, including training AI models, and for any purpose specified in our Privacy Notice, subject\n    to your opt-out rights and Vault materials as outlined below.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: the Services will use AI tools and functionalities to generate responses, data, instructions and other materials\n\
  \    based on your Input (\"Output\") or take actions on your behalf\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use automation software (bots), hacks, modifications (mods) or any other unauthorized third-party software\n    designed to modify the Services\nagent_purchases:\n  stance: conditional\n  text: When the Services take an Action on a Connected Service on your behalf, including to make a purchase, you\n    agree that (i) our Services are merely facilitating your interactions with such Connected Service\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://instinct.com\n"
source_yaml_url: https://artifacts.apis.io/instinct/ai-preferences/instinct-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Instinct's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
