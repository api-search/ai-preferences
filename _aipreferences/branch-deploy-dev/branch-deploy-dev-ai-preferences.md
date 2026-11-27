---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Deployments requested through an MCP client remain subject to your branch allowlists, your Azure DevOps permissions, and the confirmation step.
  agent_onboarding:
    stance: conditional
    text: Any workspace may connect MCP-compatible AI clients to BranchDeploy, either by signing in (for example from ChatGPT) or with an API key generated in their account.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Any workspace may connect MCP-compatible AI clients to BranchDeploy, either by signing in (for example from ChatGPT) or with an API key generated in their account.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://branch-deploy.dev/llms.txt
    x-probed: https://branch-deploy.dev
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
name: BranchDeploy
provenance_date: '2026-11-09'
provider_name: BranchDeploy
provider_slug: branch-deploy-dev
slug: branch-deploy-dev-ai-preferences
source_date: '2026-11-09'
source_filename: branch-deploy-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://branch-deploy.dev/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BranchDeploy\naid: branch-deploy-dev\nurl: https://branch-deploy.dev/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Any workspace may connect MCP-compatible AI clients to BranchDeploy, either by signing in (for example from\n    ChatGPT) or with an API key generated in their account.\nagent_onboarding:\n  stance: conditional\n  text: Any workspace may connect MCP-compatible AI clients to BranchDeploy, either by signing in (for example from\n    ChatGPT) or with an API key generated in their\
  \ account.\nagent_actions:\n  stance: conditional\n  text: Deployments requested through an MCP client remain subject to your branch allowlists, your Azure DevOps\n    permissions, and the confirmation step.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://branch-deploy.dev/llms.txt\n  x-probed: https://branch-deploy.dev\n"
source_yaml_url: https://artifacts.apis.io/branch-deploy-dev/ai-preferences/branch-deploy-dev-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from BranchDeploy's own page on 2026-11-09.
synthetic: false
tags:
- Software-as-a-Service
- Microsoft Azure
- DevOps
- Deployment
- Automation
---
