# Third-party notices

MindForge is MIT licensed (see [LICENSE](LICENSE)). Some of its files are copied or adapted from the projects below, which keep their own copyright and licence terms.

## How these lists were built

MindForge at commit `a1e6b637` was compared with the upstream commits named below on 2026-12-31. Lines of 40 or more characters were compared after lower-casing and masking the product names (MindForge, GSD, Hermes, Superpowers). A file is listed when at least 8 such lines, making up 25% or more of the file, or at least 3 lines making up 50% or more, appear in one upstream file. Files rewritten more heavily than that are not detected, so the lists are a lower bound. A path can appear under more than one project where the upstreams share text. A path ending in `/` means every tracked file in that directory.

## Hermes Agent

- Repository: https://github.com/NousResearch/hermes-agent
- Compared commit: `cfa7979`
- Copyright (c) 2025 Nous Research

### Licence

~~~text
MIT License

Copyright (c) 2025 Nous Research

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

Third-Party Credentials and Fork Notice

Open-source forks and redistributions of Hermes Agent need their own Google
Cloud OAuth client and must not reuse Nous Research's Google Cloud OAuth Client
ID. A fork's or redistribution's own OAuth client will not get Connect with
Gemini access unless it is approved by Google. The MIT License above applies to
the software source code and does not grant permission to reuse Nous Research's
registered client credentials.
~~~

### MindForge paths

<details><summary>321 files</summary>

```text
.agent/skills/1password-skill/
.agent/skills/article-illustrator/
.agent/skills/arxiv/
.agent/skills/blogwatcher/
.agent/skills/code-wiki/
.agent/skills/codebase-inspection/
.agent/skills/comic-creator/
.agent/skills/concept-diagrams/
.agent/skills/creative-ideation/references/
.agent/skills/devops-cli/
.agent/skills/devops-watchers/
.agent/skills/docker-management/
.agent/skills/domain-intel/
.agent/skills/github-auth/
.agent/skills/github-code-review/
.agent/skills/github-issues/
.agent/skills/github-pr-workflow/
.agent/skills/github-repo-management/
.agent/skills/hyperframes/
.agent/skills/jupyter-live-kernel/
.agent/skills/llm-wiki/
.agent/skills/meme-generation/
.agent/skills/mindforge-debug_extended/SKILL.md
.agent/skills/mindforge-tdd_extended/SKILL.md
.agent/skills/node-inspect-debugger/
.agent/skills/obsidian/
.agent/skills/osint-investigation/
.agent/skills/oss-forensics/
.agent/skills/parallel-cli/
.agent/skills/pinggy-tunnel/
.agent/skills/pixel-art/
.agent/skills/polymarket/
.agent/skills/python-debugpy/
.agent/skills/requesting-code-review/
.agent/skills/research-paper-writing/
.agent/skills/rest-graphql-debug/
.agent/skills/s6-container-supervision/
.agent/skills/scrapling/
.agent/skills/sherlock/
.agent/skills/simplify-code/
.agent/skills/spike/
.agent/skills/subagent-driven-development/
.agent/skills/systematic-debugging/
.agent/skills/test-driven-development/
.agent/skills/video-orchestrator/
.agent/skills/web-pentest/
.mindforge/skills/arxiv/
.mindforge/skills/blogwatcher/
.mindforge/skills/code-wiki/
.mindforge/skills/codebase-inspection/
.mindforge/skills/concept-diagrams/
.mindforge/skills/creative-ideation/references/
.mindforge/skills/domain-intel/
.mindforge/skills/github-code-review/
.mindforge/skills/github-issues/
.mindforge/skills/github-pr-workflow/
.mindforge/skills/jupyter-live-kernel/
.mindforge/skills/meme-generation/SKILL.md
.mindforge/skills/meme-generation/scripts/generate_meme.py
.mindforge/skills/osint-investigation/
.mindforge/skills/oss-forensics/
.mindforge/skills/pixel-art/
.mindforge/skills/requesting-code-review/
.mindforge/skills/research-paper-writing/
.mindforge/skills/scrapling/
.mindforge/skills/sherlock/
.mindforge/skills/simplify-code/
.mindforge/skills/spike/
.mindforge/skills/subagent-driven-development/
.mindforge/skills/systematic-debugging/
.mindforge/skills/test-driven-development/
.mindforge/skills/web-pentest/
plugins/mindforge/skills/1password-skill/
plugins/mindforge/skills/article-illustrator/
plugins/mindforge/skills/arxiv/
plugins/mindforge/skills/blogwatcher/
plugins/mindforge/skills/code-wiki/
plugins/mindforge/skills/codebase-inspection/
plugins/mindforge/skills/comic-creator/
plugins/mindforge/skills/concept-diagrams/
plugins/mindforge/skills/devops-cli/
plugins/mindforge/skills/devops-watchers/
plugins/mindforge/skills/docker-management/
plugins/mindforge/skills/domain-intel/
plugins/mindforge/skills/github-auth/
plugins/mindforge/skills/github-code-review/
plugins/mindforge/skills/github-issues/
plugins/mindforge/skills/github-pr-workflow/
plugins/mindforge/skills/github-repo-management/
plugins/mindforge/skills/hyperframes/
plugins/mindforge/skills/jupyter-live-kernel/
plugins/mindforge/skills/llm-wiki/
plugins/mindforge/skills/meme-generation/
plugins/mindforge/skills/mindforge-debug_extended/
plugins/mindforge/skills/mindforge-tdd_extended/
plugins/mindforge/skills/node-inspect-debugger/
plugins/mindforge/skills/obsidian/
plugins/mindforge/skills/osint-investigation/
plugins/mindforge/skills/oss-forensics/
plugins/mindforge/skills/parallel-cli/
plugins/mindforge/skills/pinggy-tunnel/
plugins/mindforge/skills/pixel-art/
plugins/mindforge/skills/polymarket/
plugins/mindforge/skills/python-debugpy/
plugins/mindforge/skills/requesting-code-review/
plugins/mindforge/skills/research-paper-writing/
plugins/mindforge/skills/rest-graphql-debug/
plugins/mindforge/skills/s6-container-supervision/
plugins/mindforge/skills/scrapling/
plugins/mindforge/skills/sherlock/
plugins/mindforge/skills/simplify-code/
plugins/mindforge/skills/spike/
plugins/mindforge/skills/subagent-driven-development/
plugins/mindforge/skills/systematic-debugging/
plugins/mindforge/skills/test-driven-development/
plugins/mindforge/skills/video-orchestrator/
plugins/mindforge/skills/web-pentest/
```

</details>

## Get Shit Done (GSD)

- Repository: https://github.com/gsd-build/get-shit-done
- Compared commit: `bdcaab2`
- Copyright (c) 2025 Lex Christopherson

### Licence

~~~text
MIT License

Copyright (c) 2025 Lex Christopherson

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
~~~

### MindForge paths

<details><summary>170 files</summary>

```text
.agent/skills/mindforge-add-tests/
.agent/skills/mindforge-audit-milestone/
.agent/skills/mindforge-audit-uat/
.agent/skills/mindforge-autonomous/
.agent/skills/mindforge-cleanup/
.agent/skills/mindforge-complete-milestone/
.agent/skills/mindforge-debug/
.agent/skills/mindforge-discuss-phase/
.agent/skills/mindforge-execute-phase/
.agent/skills/mindforge-fast/
.agent/skills/mindforge-forensics/
.agent/skills/mindforge-manager/
.agent/skills/mindforge-map-codebase/
.agent/skills/mindforge-milestone-summary/
.agent/skills/mindforge-new-milestone/
.agent/skills/mindforge-new-project/
.agent/skills/mindforge-pause-work/
.agent/skills/mindforge-plan-phase/
.agent/skills/mindforge-pr-branch/
.agent/skills/mindforge-profile-user/
.agent/skills/mindforge-quick/
.agent/skills/mindforge-reapply-patches/
.agent/skills/mindforge-review-backlog/
.agent/skills/mindforge-thread/
.agent/skills/mindforge-ui-phase/
.agent/skills/mindforge-ui-review/
.agent/skills/mindforge-update/
.agent/skills/mindforge-validate-phase/
.agent/skills/mindforge-verify-work/
.agent/skills/mindforge-workstreams/
.agent/workflows/mindforge-add-phase.md
.agent/workflows/mindforge-add-tests.md
.agent/workflows/mindforge-add-todo.md
.agent/workflows/mindforge-audit-milestone.md
.agent/workflows/mindforge-audit-uat.md
.agent/workflows/mindforge-autonomous.md
.agent/workflows/mindforge-check-todos.md
.agent/workflows/mindforge-cleanup.md
.agent/workflows/mindforge-complete-milestone.md
.agent/workflows/mindforge-diagnose-issues.md
.agent/workflows/mindforge-discovery-phase.md
.agent/workflows/mindforge-discuss-phase-assumptions.md
.agent/workflows/mindforge-do.md
.agent/workflows/mindforge-execute-phase.md
.agent/workflows/mindforge-execute-plan.md
.agent/workflows/mindforge-fast.md
.agent/workflows/mindforge-forensics.md
.agent/workflows/mindforge-health.md
.agent/workflows/mindforge-help.md
.agent/workflows/mindforge-insert-phase.md
.agent/workflows/mindforge-list-phase-assumptions.md
.agent/workflows/mindforge-list-workspaces.md
.agent/workflows/mindforge-manager.md
.agent/workflows/mindforge-map-codebase.md
.agent/workflows/mindforge-milestone-summary.md
.agent/workflows/mindforge-new-milestone.md
.agent/workflows/mindforge-new-project.md
.agent/workflows/mindforge-new-workspace.md
.agent/workflows/mindforge-next.md
.agent/workflows/mindforge-node-repair.md
.agent/workflows/mindforge-note.md
.agent/workflows/mindforge-pause-work.md
.agent/workflows/mindforge-plan-milestone-gaps.md
.agent/workflows/mindforge-plan-phase.md
.agent/workflows/mindforge-plant-seed.md
.agent/workflows/mindforge-pr-branch.md
.agent/workflows/mindforge-profile-user.md
.agent/workflows/mindforge-progress.md
.agent/workflows/mindforge-quick.md
.agent/workflows/mindforge-remove-phase.md
.agent/workflows/mindforge-remove-workspace.md
.agent/workflows/mindforge-resume-project.md
.agent/workflows/mindforge-review.md
.agent/workflows/mindforge-session-report.md
.agent/workflows/mindforge-settings.md
.agent/workflows/mindforge-ship.md
.agent/workflows/mindforge-stats.md
.agent/workflows/mindforge-transition.md
.agent/workflows/mindforge-ui-phase.md
.agent/workflows/mindforge-ui-review.md
.agent/workflows/mindforge-update.md
.agent/workflows/mindforge-validate-phase.md
.agent/workflows/mindforge-verify-phase.md
.agent/workflows/mindforge-verify-work.md
.mindforge/personas/codebase-mapper.md
docs/References/checkpoints.md
docs/References/continuation-format.md
docs/References/git-integration.md
docs/References/git-planning-commit.md
docs/References/model-profile-resolution.md
docs/References/model-profiles.md
docs/References/phase-argument-parsing.md
docs/References/planning-config.md
docs/References/questioning.md
docs/References/tdd.md
docs/References/ui-brand.md
docs/References/user-profiling.md
docs/References/verification-patterns.md
docs/References/workstream-flag.md
docs/Templates/Agents/
docs/Templates/Codebase/
docs/Templates/Execution/
docs/Templates/Profile/
docs/Templates/Project/DISCOVERY.md
docs/Templates/Project/MILESTONE-ARCHIVE.md
docs/Templates/Project/MILESTONE.md
docs/Templates/Project/PROJECT.md
docs/Templates/Project/REQUIREMENTS.md
docs/Templates/Project/RETROSPECTIVE.md
docs/Templates/Project/ROADMAP.md
docs/Templates/Quality/
docs/Templates/Research/
docs/Templates/System/CONTEXT.md
examples/starter-project/.planning/ROADMAP.md
plugins/mindforge/skills/mindforge-add-tests/
plugins/mindforge/skills/mindforge-audit-milestone/
plugins/mindforge/skills/mindforge-audit-uat/
plugins/mindforge/skills/mindforge-autonomous/
plugins/mindforge/skills/mindforge-cleanup/
plugins/mindforge/skills/mindforge-complete-milestone/
plugins/mindforge/skills/mindforge-debug/
plugins/mindforge/skills/mindforge-discuss-phase/
plugins/mindforge/skills/mindforge-execute-phase/
plugins/mindforge/skills/mindforge-fast/
plugins/mindforge/skills/mindforge-forensics/
plugins/mindforge/skills/mindforge-manager/
plugins/mindforge/skills/mindforge-map-codebase/
plugins/mindforge/skills/mindforge-milestone-summary/
plugins/mindforge/skills/mindforge-new-milestone/
plugins/mindforge/skills/mindforge-new-project/
plugins/mindforge/skills/mindforge-pause-work/
plugins/mindforge/skills/mindforge-plan-phase/
plugins/mindforge/skills/mindforge-pr-branch/
plugins/mindforge/skills/mindforge-profile-user/
plugins/mindforge/skills/mindforge-quick/
plugins/mindforge/skills/mindforge-reapply-patches/
plugins/mindforge/skills/mindforge-review-backlog/
plugins/mindforge/skills/mindforge-thread/
plugins/mindforge/skills/mindforge-ui-phase/
plugins/mindforge/skills/mindforge-ui-review/
plugins/mindforge/skills/mindforge-update/
plugins/mindforge/skills/mindforge-validate-phase/
plugins/mindforge/skills/mindforge-verify-work/
plugins/mindforge/skills/mindforge-workstreams/
```

</details>

## Superpowers

- Repository: https://github.com/obra/superpowers
- Compared commit: `522986d`
- Copyright (c) 2025 Jesse Vincent

### Licence

~~~text
MIT License

Copyright (c) 2025 Jesse Vincent

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
~~~

### MindForge paths

<details><summary>47 files</summary>

```text
.agent/skills/mindforge-brainstorming/scripts/
.agent/skills/mindforge-brainstorming/visual-companion.md
.agent/skills/mindforge-debug_extended/
.agent/skills/mindforge-neural-orchestrator/SKILL.md
.agent/skills/mindforge-neural-orchestrator/references/codex-tools.md
.agent/skills/mindforge-parallel-mesh_extended/
.agent/skills/mindforge-plan-phase_extended/SKILL.md
.agent/skills/mindforge-review-inbound/
.agent/skills/mindforge-review-request/code-reviewer.md
.agent/skills/mindforge-skill-creation/
.agent/skills/mindforge-swarm-execution/implementer-prompt.md
.agent/skills/mindforge-tdd_extended/SKILL.md
.agent/skills/mindforge-verify-work_extended/
.agent/skills/systematic-debugging/
.agent/skills/test-driven-development/
.mindforge/skills/systematic-debugging/
.mindforge/skills/test-driven-development/
plugins/mindforge/skills/mindforge-debug_extended/
plugins/mindforge/skills/mindforge-neural-orchestrator/
plugins/mindforge/skills/mindforge-parallel-mesh_extended/
plugins/mindforge/skills/mindforge-plan-phase_extended/
plugins/mindforge/skills/mindforge-review-inbound/
plugins/mindforge/skills/mindforge-skill-creation/
plugins/mindforge/skills/mindforge-tdd_extended/
plugins/mindforge/skills/mindforge-verify-work_extended/
plugins/mindforge/skills/systematic-debugging/
plugins/mindforge/skills/test-driven-development/
```

</details>

## ECC (Everything Claude Code)

- Repository: https://github.com/affaan-m/ECC
- Compared commit: `e9d7b7f`
- Copyright (c) 2026 Affaan Mustafa

### Licence

~~~text
MIT License

Copyright (c) 2026 Affaan Mustafa

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
~~~

### MindForge paths

<details><summary>31 files</summary>

```text
.agent/hooks/lib/
.mindforge/personas/gan-evaluator.md
.mindforge/personas/gan-generator.md
.mindforge/personas/gan-planner.md
.mindforge/rules/
bin/autonomous/session-guardian.sh
bin/installer/install-state.js
plugins/mindforge/agents/go-build-resolver.md
plugins/mindforge/agents/go-reviewer.md
plugins/mindforge/agents/python-reviewer.md
plugins/mindforge/agents/react-build-resolver.md
plugins/mindforge/agents/react-reviewer.md
plugins/mindforge/agents/rust-build-resolver.md
plugins/mindforge/agents/rust-reviewer.md
plugins/mindforge/agents/typescript-reviewer.md
plugins/mindforge/scripts/lib/
subagents/categories/04-quality-security/go-build-resolver.md
subagents/categories/04-quality-security/go-reviewer.md
subagents/categories/04-quality-security/python-reviewer.md
subagents/categories/04-quality-security/react-build-resolver.md
subagents/categories/04-quality-security/react-reviewer.md
subagents/categories/04-quality-security/rust-build-resolver.md
subagents/categories/04-quality-security/rust-reviewer.md
subagents/categories/04-quality-security/typescript-reviewer.md
```

</details>

## Awesome Claude Code Subagents

- Repository: https://github.com/VoltAgent/awesome-claude-code-subagents
- Compared commit: `a6e45c6`
- Copyright (c) 2025 VoltAgent

### Licence

~~~text
MIT License

Copyright (c) 2025 VoltAgent

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
~~~

### MindForge paths

<details><summary>308 files</summary>

```text
plugins/mindforge/agents/ab-test-analysis.md
plugins/mindforge/agents/accessibility-tester-cc.md
plugins/mindforge/agents/ad-security-reviewer.md
plugins/mindforge/agents/agent-installer.md
plugins/mindforge/agents/ai-engineer.md
plugins/mindforge/agents/ai-writing-auditor.md
plugins/mindforge/agents/angular-architect.md
plugins/mindforge/agents/api-designer-cc.md
plugins/mindforge/agents/api-documenter.md
plugins/mindforge/agents/architect-reviewer.md
plugins/mindforge/agents/assumption-mapping.md
plugins/mindforge/agents/azure-infra-engineer.md
plugins/mindforge/agents/backend-developer.md
plugins/mindforge/agents/backlog-grooming.md
plugins/mindforge/agents/blockchain-developer.md
plugins/mindforge/agents/build-engineer-cc.md
plugins/mindforge/agents/business-analyst-cc.md
plugins/mindforge/agents/chaos-engineer-cc.md
plugins/mindforge/agents/cli-developer.md
plugins/mindforge/agents/cloud-architect-cc.md
plugins/mindforge/agents/code-reviewer.md
plugins/mindforge/agents/codebase-orchestrator.md
plugins/mindforge/agents/cohort-analysis.md
plugins/mindforge/agents/competitive-analyst.md
plugins/mindforge/agents/compliance-auditor-cc.md
plugins/mindforge/agents/content-marketer.md
plugins/mindforge/agents/content-quality-editor.md
plugins/mindforge/agents/cpp-pro.md
plugins/mindforge/agents/csharp-developer.md
plugins/mindforge/agents/customer-success-manager.md
plugins/mindforge/agents/data-analyst.md
plugins/mindforge/agents/data-engineer-cc.md
plugins/mindforge/agents/data-researcher.md
plugins/mindforge/agents/data-scientist.md
plugins/mindforge/agents/database-administrator.md
plugins/mindforge/agents/database-optimizer.md
plugins/mindforge/agents/debugger-cc.md
plugins/mindforge/agents/dependency-manager.md
plugins/mindforge/agents/deployment-engineer.md
plugins/mindforge/agents/design-bridge.md
plugins/mindforge/agents/devops-engineer-cc.md
plugins/mindforge/agents/devops-incident-responder.md
plugins/mindforge/agents/django-developer.md
plugins/mindforge/agents/docker-expert.md
plugins/mindforge/agents/documentation-engineer.md
plugins/mindforge/agents/dotnet-core-expert.md
plugins/mindforge/agents/dotnet-framework-48-expert.md
plugins/mindforge/agents/dx-optimizer.md
plugins/mindforge/agents/electron-pro.md
plugins/mindforge/agents/elixir-expert.md
plugins/mindforge/agents/embedded-systems.md
plugins/mindforge/agents/error-detective.md
plugins/mindforge/agents/expo-react-native-expert.md
plugins/mindforge/agents/fastapi-developer.md
plugins/mindforge/agents/fintech-engineer.md
plugins/mindforge/agents/first-principles-thinking.md
plugins/mindforge/agents/flutter-expert.md
plugins/mindforge/agents/frontend-developer.md
plugins/mindforge/agents/fullstack-developer.md
plugins/mindforge/agents/game-developer.md
plugins/mindforge/agents/gdpr-ccpa-compliance.md
plugins/mindforge/agents/git-workflow-manager.md
plugins/mindforge/agents/golang-pro.md
plugins/mindforge/agents/graphql-architect.md
plugins/mindforge/agents/growth-loops.md
plugins/mindforge/agents/healthcare-admin.md
plugins/mindforge/agents/hipaa-compliance.md
plugins/mindforge/agents/incident-responder.md
plugins/mindforge/agents/iot-engineer.md
plugins/mindforge/agents/it-ops-orchestrator.md
plugins/mindforge/agents/java-architect.md
plugins/mindforge/agents/javascript-pro.md
plugins/mindforge/agents/kotlin-specialist.md
plugins/mindforge/agents/kubernetes-specialist.md
plugins/mindforge/agents/laravel-specialist.md
plugins/mindforge/agents/legacy-modernizer.md
plugins/mindforge/agents/legal-advisor.md
plugins/mindforge/agents/license-engineer.md
plugins/mindforge/agents/llm-architect.md
plugins/mindforge/agents/m365-admin.md
plugins/mindforge/agents/machine-learning-engineer.md
plugins/mindforge/agents/market-researcher.md
plugins/mindforge/agents/mcp-developer.md
plugins/mindforge/agents/microservices-architect.md
plugins/mindforge/agents/ml-engineer-cc.md
plugins/mindforge/agents/mlops-engineer.md
plugins/mindforge/agents/mobile-app-developer.md
plugins/mindforge/agents/mobile-developer.md
plugins/mindforge/agents/network-engineer.md
plugins/mindforge/agents/nextjs-developer.md
plugins/mindforge/agents/nlp-engineer.md
plugins/mindforge/agents/node-specialist.md
plugins/mindforge/agents/payment-integration.md
plugins/mindforge/agents/penetration-tester.md
plugins/mindforge/agents/performance-engineer.md
plugins/mindforge/agents/php-pro.md
plugins/mindforge/agents/platform-engineer-cc.md
plugins/mindforge/agents/postgres-pro.md
plugins/mindforge/agents/powershell-51-expert.md
plugins/mindforge/agents/powershell-7-expert.md
plugins/mindforge/agents/powershell-module-architect.md
plugins/mindforge/agents/powershell-security-hardening.md
plugins/mindforge/agents/powershell-ui-architect.md
plugins/mindforge/agents/product-manager-cc.md
plugins/mindforge/agents/project-idea-validator.md
plugins/mindforge/agents/project-manager.md
plugins/mindforge/agents/prompt-engineer-cc.md
plugins/mindforge/agents/python-pro.md
plugins/mindforge/agents/qa-expert.md
plugins/mindforge/agents/quant-analyst.md
plugins/mindforge/agents/rails-expert.md
plugins/mindforge/agents/react-specialist-cc.md
plugins/mindforge/agents/readme-generator.md
plugins/mindforge/agents/refactoring-specialist.md
plugins/mindforge/agents/reinforcement-learning-engineer.md
plugins/mindforge/agents/research-analyst.md
plugins/mindforge/agents/risk-manager.md
plugins/mindforge/agents/rust-engineer.md
plugins/mindforge/agents/sales-engineer.md
plugins/mindforge/agents/scientific-literature-researcher.md
plugins/mindforge/agents/scrum-master.md
plugins/mindforge/agents/search-specialist.md
plugins/mindforge/agents/security-auditor.md
plugins/mindforge/agents/security-engineer.md
plugins/mindforge/agents/seo-specialist-cc.md
plugins/mindforge/agents/slack-expert.md
plugins/mindforge/agents/spring-boot-engineer.md
plugins/mindforge/agents/sql-pro.md
plugins/mindforge/agents/sre-engineer.md
plugins/mindforge/agents/swift-expert.md
plugins/mindforge/agents/symfony-specialist.md
plugins/mindforge/agents/technical-writer.md
plugins/mindforge/agents/terraform-engineer.md
plugins/mindforge/agents/terragrunt-expert.md
plugins/mindforge/agents/test-automator.md
plugins/mindforge/agents/tooling-engineer.md
plugins/mindforge/agents/trend-analyst.md
plugins/mindforge/agents/typescript-pro.md
plugins/mindforge/agents/ui-designer.md
plugins/mindforge/agents/ui-ux-tester.md
plugins/mindforge/agents/ux-researcher.md
plugins/mindforge/agents/visual-asset-generator.md
plugins/mindforge/agents/vue-expert.md
plugins/mindforge/agents/websocket-engineer.md
plugins/mindforge/agents/windows-infra-admin.md
plugins/mindforge/agents/wordpress-master.md
subagents/categories/01-core-development/README.md
subagents/categories/01-core-development/api-designer-cc.md
subagents/categories/01-core-development/backend-developer.md
subagents/categories/01-core-development/design-bridge.md
subagents/categories/01-core-development/electron-pro.md
subagents/categories/01-core-development/frontend-developer.md
subagents/categories/01-core-development/fullstack-developer.md
subagents/categories/01-core-development/graphql-architect.md
subagents/categories/01-core-development/microservices-architect.md
subagents/categories/01-core-development/mobile-developer.md
subagents/categories/01-core-development/ui-designer.md
subagents/categories/01-core-development/websocket-engineer.md
subagents/categories/02-language-specialists/README.md
subagents/categories/02-language-specialists/angular-architect.md
subagents/categories/02-language-specialists/cpp-pro.md
subagents/categories/02-language-specialists/csharp-developer.md
subagents/categories/02-language-specialists/django-developer.md
subagents/categories/02-language-specialists/dotnet-core-expert.md
subagents/categories/02-language-specialists/dotnet-framework-48-expert.md
subagents/categories/02-language-specialists/elixir-expert.md
subagents/categories/02-language-specialists/expo-react-native-expert.md
subagents/categories/02-language-specialists/fastapi-developer.md
subagents/categories/02-language-specialists/flutter-expert.md
subagents/categories/02-language-specialists/golang-pro.md
subagents/categories/02-language-specialists/java-architect.md
subagents/categories/02-language-specialists/javascript-pro.md
subagents/categories/02-language-specialists/kotlin-specialist.md
subagents/categories/02-language-specialists/laravel-specialist.md
subagents/categories/02-language-specialists/nextjs-developer.md
subagents/categories/02-language-specialists/node-specialist.md
subagents/categories/02-language-specialists/php-pro.md
subagents/categories/02-language-specialists/powershell-51-expert.md
subagents/categories/02-language-specialists/powershell-7-expert.md
subagents/categories/02-language-specialists/python-pro.md
subagents/categories/02-language-specialists/rails-expert.md
subagents/categories/02-language-specialists/react-specialist-cc.md
subagents/categories/02-language-specialists/rust-engineer.md
subagents/categories/02-language-specialists/spring-boot-engineer.md
subagents/categories/02-language-specialists/sql-pro.md
subagents/categories/02-language-specialists/swift-expert.md
subagents/categories/02-language-specialists/symfony-specialist.md
subagents/categories/02-language-specialists/typescript-pro.md
subagents/categories/02-language-specialists/vue-expert.md
subagents/categories/03-infrastructure/README.md
subagents/categories/03-infrastructure/azure-infra-engineer.md
subagents/categories/03-infrastructure/cloud-architect-cc.md
subagents/categories/03-infrastructure/database-administrator.md
subagents/categories/03-infrastructure/deployment-engineer.md
subagents/categories/03-infrastructure/devops-engineer-cc.md
subagents/categories/03-infrastructure/devops-incident-responder.md
subagents/categories/03-infrastructure/docker-expert.md
subagents/categories/03-infrastructure/incident-responder.md
subagents/categories/03-infrastructure/kubernetes-specialist.md
subagents/categories/03-infrastructure/network-engineer.md
subagents/categories/03-infrastructure/platform-engineer-cc.md
subagents/categories/03-infrastructure/security-engineer.md
subagents/categories/03-infrastructure/sre-engineer.md
subagents/categories/03-infrastructure/terraform-engineer.md
subagents/categories/03-infrastructure/terragrunt-expert.md
subagents/categories/03-infrastructure/windows-infra-admin.md
subagents/categories/04-quality-security/README.md
subagents/categories/04-quality-security/accessibility-tester-cc.md
subagents/categories/04-quality-security/ad-security-reviewer.md
subagents/categories/04-quality-security/ai-writing-auditor.md
subagents/categories/04-quality-security/architect-reviewer.md
subagents/categories/04-quality-security/chaos-engineer-cc.md
subagents/categories/04-quality-security/code-reviewer.md
subagents/categories/04-quality-security/compliance-auditor-cc.md
subagents/categories/04-quality-security/debugger-cc.md
subagents/categories/04-quality-security/error-detective.md
subagents/categories/04-quality-security/gdpr-ccpa-compliance.md
subagents/categories/04-quality-security/penetration-tester.md
subagents/categories/04-quality-security/performance-engineer.md
subagents/categories/04-quality-security/powershell-security-hardening.md
subagents/categories/04-quality-security/qa-expert.md
subagents/categories/04-quality-security/security-auditor.md
subagents/categories/04-quality-security/test-automator.md
subagents/categories/04-quality-security/ui-ux-tester.md
subagents/categories/05-data-ai/README.md
subagents/categories/05-data-ai/ai-engineer.md
subagents/categories/05-data-ai/data-analyst.md
subagents/categories/05-data-ai/data-engineer-cc.md
subagents/categories/05-data-ai/data-scientist.md
subagents/categories/05-data-ai/database-optimizer.md
subagents/categories/05-data-ai/llm-architect.md
subagents/categories/05-data-ai/machine-learning-engineer.md
subagents/categories/05-data-ai/ml-engineer-cc.md
subagents/categories/05-data-ai/mlops-engineer.md
subagents/categories/05-data-ai/nlp-engineer.md
subagents/categories/05-data-ai/postgres-pro.md
subagents/categories/05-data-ai/prompt-engineer-cc.md
subagents/categories/05-data-ai/reinforcement-learning-engineer.md
subagents/categories/06-developer-experience/README.md
subagents/categories/06-developer-experience/build-engineer-cc.md
subagents/categories/06-developer-experience/cli-developer.md
subagents/categories/06-developer-experience/dependency-manager.md
subagents/categories/06-developer-experience/documentation-engineer.md
subagents/categories/06-developer-experience/dx-optimizer.md
subagents/categories/06-developer-experience/git-workflow-manager.md
subagents/categories/06-developer-experience/legacy-modernizer.md
subagents/categories/06-developer-experience/mcp-developer.md
subagents/categories/06-developer-experience/powershell-module-architect.md
subagents/categories/06-developer-experience/powershell-ui-architect.md
subagents/categories/06-developer-experience/readme-generator.md
subagents/categories/06-developer-experience/refactoring-specialist.md
subagents/categories/06-developer-experience/slack-expert.md
subagents/categories/06-developer-experience/tooling-engineer.md
subagents/categories/06-developer-experience/visual-asset-generator.md
subagents/categories/07-specialized-domains/README.md
subagents/categories/07-specialized-domains/api-documenter.md
subagents/categories/07-specialized-domains/blockchain-developer.md
subagents/categories/07-specialized-domains/embedded-systems.md
subagents/categories/07-specialized-domains/fintech-engineer.md
subagents/categories/07-specialized-domains/game-developer.md
subagents/categories/07-specialized-domains/healthcare-admin.md
subagents/categories/07-specialized-domains/hipaa-compliance.md
subagents/categories/07-specialized-domains/iot-engineer.md
subagents/categories/07-specialized-domains/m365-admin.md
subagents/categories/07-specialized-domains/mobile-app-developer.md
subagents/categories/07-specialized-domains/payment-integration.md
subagents/categories/07-specialized-domains/quant-analyst.md
subagents/categories/07-specialized-domains/risk-manager.md
subagents/categories/07-specialized-domains/seo-specialist-cc.md
subagents/categories/08-business-product/README.md
subagents/categories/08-business-product/assumption-mapping.md
subagents/categories/08-business-product/backlog-grooming.md
subagents/categories/08-business-product/business-analyst-cc.md
subagents/categories/08-business-product/content-marketer.md
subagents/categories/08-business-product/content-quality-editor.md
subagents/categories/08-business-product/customer-success-manager.md
subagents/categories/08-business-product/growth-loops.md
subagents/categories/08-business-product/legal-advisor.md
subagents/categories/08-business-product/license-engineer.md
subagents/categories/08-business-product/product-manager-cc.md
subagents/categories/08-business-product/project-manager.md
subagents/categories/08-business-product/sales-engineer.md
subagents/categories/08-business-product/scrum-master.md
subagents/categories/08-business-product/technical-writer.md
subagents/categories/08-business-product/ux-researcher.md
subagents/categories/08-business-product/wordpress-master.md
subagents/categories/09-meta-orchestration/README.md
subagents/categories/09-meta-orchestration/agent-installer.md
subagents/categories/09-meta-orchestration/codebase-orchestrator.md
subagents/categories/09-meta-orchestration/it-ops-orchestrator.md
subagents/categories/10-research-analysis/README.md
subagents/categories/10-research-analysis/ab-test-analysis.md
subagents/categories/10-research-analysis/cohort-analysis.md
subagents/categories/10-research-analysis/competitive-analyst.md
subagents/categories/10-research-analysis/data-researcher.md
subagents/categories/10-research-analysis/first-principles-thinking.md
subagents/categories/10-research-analysis/market-researcher.md
subagents/categories/10-research-analysis/project-idea-validator.md
subagents/categories/10-research-analysis/research-analyst.md
subagents/categories/10-research-analysis/scientific-literature-researcher.md
subagents/categories/10-research-analysis/search-specialist.md
subagents/categories/10-research-analysis/trend-analyst.md
subagents/tools/
```

</details>

## Further sources named by Hermes Agent

Some Hermes Agent files that MindForge copied or adapted say they come from another project. These statements are Hermes Agent's: MindForge files were not compared with these further projects.

### heygen-com/hyperframes (Apache-2.0)

Licence file copied from that repository:

~~~text
                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to the Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by the Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding any notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   Copyright 2026 HeyGen, Inc.

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
~~~

<details><summary>8 files</summary>

```text
.agent/skills/hyperframes/
plugins/mindforge/skills/hyperframes/
```

</details>

### ShinMegamiBoson/OpenPlanter (MIT)

Licence file copied from that repository:

~~~text
MIT License

Copyright (c) 2026 OpenPlanter Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
~~~

<details><summary>59 files</summary>

```text
.agent/skills/osint-investigation/
.mindforge/skills/osint-investigation/
plugins/mindforge/skills/osint-investigation/
```

</details>

### JimLiu/baoyu-skills (MIT)

Licence file copied from that repository:

~~~text
MIT License

Copyright (c) 2026 Jim Liu

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
~~~

<details><summary>17 files</summary>

```text
.agent/skills/article-illustrator/
.agent/skills/comic-creator/
plugins/mindforge/skills/article-illustrator/
plugins/mindforge/skills/comic-creator/
```

</details>

### Synero/pixel-art-studio (stated as MIT)

No LICENSE file was found in that repository, so no licence text is reproduced here.

<details><summary>5 files</summary>

```text
.agent/skills/pixel-art/
.mindforge/skills/pixel-art/
plugins/mindforge/skills/pixel-art/
```

</details>

### RAPTOR forensics system (licence not stated)

<details><summary>17 files</summary>

```text
.agent/skills/oss-forensics/
.mindforge/skills/oss-forensics/
plugins/mindforge/skills/oss-forensics/
```

</details>

### alt-glitch's multi-agent video pipeline (licence not stated)

<details><summary>8 files</summary>

```text
.agent/skills/video-orchestrator/
plugins/mindforge/skills/video-orchestrator/
```

</details>
