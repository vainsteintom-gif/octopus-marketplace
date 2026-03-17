# Octopus Mind Marketplace

Bundle registry for [Octopus Mind](https://github.com/vainsteintom-gif/worlds) — cognitive OS with entity graph, agents, and skills.

## Install a Bundle

From Octopus Mind UI: **Apps → Browse Marketplace → Install**

Or via API:
```bash
curl -X POST "http://localhost:8080/api/marketplace/install?name=@tom/adhd-couple"
```

## Available Bundles

| Bundle | Description | Variants | Agent |
|--------|-------------|----------|-------|
| 🧠 **ADHD Couple** | Joint ADHD management | Couple / Solo | ADHD Coach |
| 📊 **Product Management** | Sprint tracking, features | Scrum / Kanban / Shape Up | PM Tracker |
| 🔍 **Epistemic Lite** | Simple decision tracking | Default | Evidence Reviewer |

## Create Your Own Bundle

See [bundle.yaml specification](https://github.com/vainsteintom-gif/worlds/blob/master/meta-os/entities/knowledge/bundle-marketplace-spec.yaml).

```yaml
# bundles/my-bundle/bundle.yaml
name: "My Bundle"
version: "1.0"
schemas: [...]
skills: [...]
agent: { name: "...", role: "..." }
```

## Registry Format

`registry.json` — flat JSON with all bundle entries. Namespace: `@author/bundle-name`.
