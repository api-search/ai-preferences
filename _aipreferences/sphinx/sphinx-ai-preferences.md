---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access, search, or otherwise use any portion of the Service through the use of any engine, software, tool, agent, device, or mechanism (including spiders, robots, crawlers, and data mining tools) other than the software or search agents provided by SphinxML
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: By using one of these tools, you hereby authorize SphinxML to transfer that information to the applicable Third-Party Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://sphinx.ai
  train_ai:
    stance: prohibited
    text: SphinxML shall not permit Third-Party LLM Providers using User Content to train, update, improve, or modify any algorithmic or artificial intelligence models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sphinx
provenance_date: '2026-11-10'
provider_name: Sphinx
provider_slug: sphinx
slug: sphinx-ai-preferences
source_date: '2026-11-10'
source_filename: sphinx-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sphinx.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sphinx\naid: sphinx\nurl: https://sphinx.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: SphinxML shall not permit Third-Party LLM Providers using User Content to train, update, improve, or modify\n    any algorithmic or artificial intelligence models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: By using one of these tools, you hereby authorize SphinxML to transfer that information to the applicable\n    Third-Party Services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text:\
  \ access, search, or otherwise use any portion of the Service through the use of any engine, software, tool,\n    agent, device, or mechanism (including spiders, robots, crawlers, and data mining tools) other than the software\n    or search agents provided by SphinxML\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://sphinx.ai\n"
source_yaml_url: https://artifacts.apis.io/sphinx/ai-preferences/sphinx-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Sphinx's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Data Science
- Data Governance
- Analytics
- AI Agents
- Developer Tools
- Jupyter
- LLM
- Data Reliability
---
