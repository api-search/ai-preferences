---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Do not upload malicious code, probe or overload our systems, try to access accounts or data that are not yours, or use bots to crawl the service.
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
    llms_txt_url: https://www.getmodern.ai/llms.txt
    x-probed: https://getmodern.ai
  train_ai:
    stance: prohibited
    text: We do not use your data to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Modern
provenance_date: '2026-11-09'
provider_name: Modern
provider_slug: getmodern-ai
slug: getmodern-ai-ai-preferences
source_date: '2026-11-09'
source_filename: getmodern-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.getmodern.ai/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Modern\naid: getmodern-ai\nurl: https://www.getmodern.ai/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your data to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Do not upload malicious code, probe or overload our systems, try to access accounts or data that are not\n    yours, or use bots to crawl the service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.getmodern.ai/llms.txt\n  x-probed: https://getmodern.ai\n"
source_yaml_url: https://artifacts.apis.io/getmodern-ai/ai-preferences/getmodern-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Modern's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Finance
- Automation
- Accounts Receivable
---
