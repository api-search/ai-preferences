---
claim_count: 5
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Each request by an Agent Operator must carry a valid identity credential
  agent_onboarding:
    stance: allowed
    text: by click-through when registering an agent
  agent_purchases:
    stance: conditional
    text: Commerce transactions (quote, reserve, settle, refund) executed against a Supplier Terminal are governed by the Supplier's terms of sale and applicable law.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://facet.llc/llms.txt
    x-probed: https://facet.llc
  train_ai:
    stance: conditional
    text: Facet does not use Customer Data to train foundational models, other than aggregated, de-identified signals used for anomaly detection, classifier calibration, and similar operational purposes
  train_genai:
    stance: prohibited
    text: train foundational models on Terminal responses without a separate written license from the Supplier
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Facet
provenance_date: '2026-11-09'
provider_name: Facet
provider_slug: facet-llc
slug: facet-llc-ai-preferences
source_date: '2026-11-09'
source_filename: facet-llc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://facet.llc/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Facet\naid: facet-llc\nurl: https://facet.llc/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Facet does not use Customer Data to train foundational models, other than aggregated, de-identified signals\n    used for anomaly detection, classifier calibration, and similar operational purposes\ntrain_genai:\n  stance: prohibited\n  text: train foundational models on Terminal responses without a separate written license from the Supplier\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: by click-through when registering an agent\nagent_actions:\n\
  \  stance: conditional\n  text: Each request by an Agent Operator must carry a valid identity credential\nagent_purchases:\n  stance: conditional\n  text: Commerce transactions (quote, reserve, settle, refund) executed against a Supplier Terminal are governed\n    by the Supplier's terms of sale and applicable law.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://facet.llc/llms.txt\n  x-probed: https://facet.llc\n"
source_yaml_url: https://artifacts.apis.io/facet-llc/ai-preferences/facet-llc-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 5 quoted statements, read from Facet's own page on 2026-11-09.
synthetic: false
tags:
- Commerce
- Payments
- Artificial Intelligence
- Agentic Commerce
- Marketplace
---
