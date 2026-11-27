---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Violations of this Agreement include, but are not limited to, any attempt to avoid user authentication or security of any host, network, or account.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: https://www.donorsearch.net/llms.txt
    x-probed: https://donorsearch.net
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
name: DonorSearch
provenance_date: '2026-11-09'
provider_name: DonorSearch
provider_slug: donorsearch
slug: donorsearch-ai-preferences
source_date: '2026-11-09'
source_filename: donorsearch-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.donorsearch.net/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DonorSearch\naid: donorsearch\nurl: https://www.donorsearch.net/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Violations of this Agreement include, but are not limited to, any attempt to avoid user authentication or\n    security of any host, network, or account.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n\
  \  ai_txt_url: null\n  llms_txt_url: https://www.donorsearch.net/llms.txt\n  x-probed: https://donorsearch.net\n"
source_yaml_url: https://artifacts.apis.io/donorsearch/ai-preferences/donorsearch-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from DonorSearch's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Non-Profit
- Fundraising
- Donor Research
---
