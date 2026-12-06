# Pupfish Plugins

Claude Code plugin marketplace by [Pupfish Analytics](https://pupfish.io).

## Installation

### From the Claude Code desktop UI

1. In the left sidebar under **Personal plugins**, click the **+** button.
2. Choose **Create plugin → Add marketplace**.
3. In the URL field, enter `Pupfish-LLC/claude-plugins`, then click **Sync**.
4. Once the marketplace is synced, click the **+** button again and choose **Browse plugins** to install any of the plugins below.

### From the command line

```
/plugin marketplace add Pupfish-LLC/claude-plugins
/plugin install qlik-advisor@pupfish
```

## Available Plugins

### [Qlik Advisor by Pupfish](https://github.com/Pupfish-LLC/qlik-advisor)

Make Claude better at Qlik. Five skills that give Claude the Qlik knowledge it's missing, checked against Qlik's documentation and tested in Qlik Cloud.

- Load scripts and data models, expressions and set analysis, sheets and charts, Qlik Cloud administration, and Qlik Answers
- On 21 hard Qlik problems, Claude Opus solved 10 percent alone and 68 percent with the plugin
- Text only, with no programs, hooks or servers

Install: `/plugin install qlik-advisor@pupfish`

### [qlik-agents](https://github.com/Pupfish-LLC/qlik-agents)

A multi-agent development pipeline for Qlik Sense. You provide source materials and requirements; the pipeline produces production-grade load scripts, expressions, visualization specs, QA reports, and documentation through a structured 9-phase workflow with approval gates and execution validation.

Most Qlik developers will prefer [Qlik Advisor by Pupfish](https://github.com/Pupfish-LLC/qlik-advisor) for ad-hoc work. Reach for `qlik-agents` when you want the full structured pipeline from requirements through documentation.

Install: `/plugin install qlik-agents@pupfish`

### [model-picker](https://github.com/Pupfish-LLC/model-picker)

Use the right Claude model for the job. Ask Claude which model and effort level a piece of work needs, from Haiku 5.5 to Fable 5.2, and get one clear pick with the reason behind it.

- One skill that matches a task to a model and effort level, based on the stakes, the kind of work and how you pay for Claude
- The published evidence behind each pick, with sources and dates
- 8 ready-made agent files for Claude Code, installed only when you ask, plus a way to verify which model each agent really ran on
- Updated when Anthropic releases or changes a model

Install: `/plugin install model-picker@pupfish`

## Moving from qlik-toolkit

qlik-toolkit is no longer listed here. Qlik Advisor by Pupfish replaces it, with skills rewritten and tested on hard Qlik problems. It has no agents and no script check hook. If you have qlik-toolkit installed, it keeps working but gets no updates. To switch:

1. Uninstall it: `/plugin uninstall qlik-toolkit@pupfish`
2. Update this marketplace: `/plugin marketplace update pupfish`
3. Install the new plugin: `/plugin install qlik-advisor@pupfish`

If you still have `pupfish-qlik`, the older name of qlik-toolkit, uninstall it the same way.

## Author

[Pupfish Analytics](https://pupfish.io)
