---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any data mining, robots, scraping, or similar automated data gathering methods on the Services;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Use the Services or any content with any third-party artificial intelligence or machine learning tool, large language model, or API without prior written consent of DiligenceSquared;
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.diligencesquared.com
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
name: Diligencesquared
provenance_date: '2026-11-09'
provider_name: Diligencesquared
provider_slug: diligencesquared-inc
slug: diligencesquared-inc-ai-preferences
source_date: '2026-11-09'
source_filename: diligencesquared-inc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.diligencesquared.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Diligencesquared\naid: diligencesquared-inc\nurl: https://www.diligencesquared.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Use the Services or any content with any third-party artificial intelligence or machine learning tool, large\n    language model, or API without prior written consent of DiligenceSquared;\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any data mining, robots, scraping, or similar automated data\
  \ gathering methods on the Services;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.diligencesquared.com\n"
source_yaml_url: https://artifacts.apis.io/diligencesquared-inc/ai-preferences/diligencesquared-inc-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Diligencesquared's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Due Diligence
- Market Research
- Private Equity
- Artificial Intelligence
- AI Agents
- Investment Research
- Y Combinator
---
