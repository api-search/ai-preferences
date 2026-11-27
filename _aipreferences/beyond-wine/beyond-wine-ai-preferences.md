---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Systematic querying designed to reconstruct a substantial part of the database is bulk extraction and is prohibited by License §4, regardless of rate-limit compliance.
  agent_onboarding:
    stance: conditional
    text: To call the API you must register, obtain an API key, and accept these Terms and the License.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Your rights to access, train on, retrieve, quote, and cite the Licensed Material — and the limits on bulk extraction, redistribution, and competing datasets — are set by the License.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://beyond.wine/llms.txt
    x-probed: https://beyond.wine
  train_ai:
    stance: conditional
    text: Your rights to access, train on, retrieve, quote, and cite the Licensed Material — and the limits on bulk extraction, redistribution, and competing datasets — are set by the License.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Beyond Wine
provenance_date: '2026-11-09'
provider_name: Beyond Wine
provider_slug: beyond-wine
slug: beyond-wine-ai-preferences
source_date: '2026-11-09'
source_filename: beyond-wine-ai-preferences.yml
source_heading: AI Preferences
source_page: https://beyond.wine/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Beyond Wine\naid: beyond-wine\nurl: https://beyond.wine/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Your rights to access, train on, retrieve, quote, and cite the Licensed Material — and the limits on bulk\n    extraction, redistribution, and competing datasets — are set by the License.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Your rights to access, train on, retrieve, quote, and cite the Licensed Material — and the limits on bulk\n    extraction, redistribution, and competing datasets — are set by the License.\nagent_onboarding:\n\
  \  stance: conditional\n  text: To call the API you must register, obtain an API key, and accept these Terms and the License.\nagent_actions:\n  stance: prohibited\n  text: Systematic querying designed to reconstruct a substantial part of the database is bulk extraction and is\n    prohibited by License §4, regardless of rate-limit compliance.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://beyond.wine/llms.txt\n  x-probed: https://beyond.wine\n"
source_yaml_url: https://artifacts.apis.io/beyond-wine/ai-preferences/beyond-wine-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Beyond Wine's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Beverages
- Non-Alcoholic
- Specialty Drinks
- Knowledge Base
---
