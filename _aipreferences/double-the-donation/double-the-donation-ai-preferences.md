---
claim_count: 1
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://doublethedonation.com/llms.txt
    x-probed: https://doublethedonation.com
  train_ai:
    stance: prohibited
    text: Provider does not and shall not use any Client Data to train, fine-tune, or otherwise improve any AI models or algorithms.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Double the Donation
provenance_date: '2026-11-09'
provider_name: Double the Donation
provider_slug: double-the-donation
slug: double-the-donation-ai-preferences
source_date: '2026-11-09'
source_filename: double-the-donation-ai-preferences.yml
source_heading: AI Preferences
source_page: https://doublethedonation.com/master-terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Double the Donation\naid: double-the-donation\nurl: https://doublethedonation.com/master-terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Provider does not and shall not use any Client Data to train, fine-tune, or otherwise improve any AI models\n    or algorithms.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://doublethedonation.com/llms.txt\n  x-probed: https://doublethedonation.com\n"
source_yaml_url: https://artifacts.apis.io/double-the-donation/ai-preferences/double-the-donation-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Double the Donation's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Non-Profit
- Fundraising
- Matching Gifts
- Software-as-a-Service
---
