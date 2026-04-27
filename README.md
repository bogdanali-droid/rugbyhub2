# RugbyHub2

Hub digital pentru academia de rugby pentru copii — comunicare cu părinții, social media, organizare turnee și conținut sportiv pentru juniori.

## Echipa AI

Agenții Claude Code activi se găsesc în [`.claude/agents/`](.claude/agents/). Sunt sincronizați cu repository-ul central [`bogdanali-droid/ai-team`](https://github.com/bogdanali-droid/ai-team).

| Agent | Rol | Model |
|-------|-----|-------|
| @rares | Manager Rugby Academy | haiku |
| @ana-pm | Project manager & coordonare | haiku |
| @cosmin | Full-stack web developer | haiku |
| @lucian | Expert programare web (architect) | opus |
| @ion | Social media & marketing | haiku |
| @code-reviewer | Review cod (calitate & securitate) | sonnet |
| @debugger | Diagnoză & rezolvare bug-uri | sonnet |
| @planner | Planuri de implementare | opus |
| @test-runner | Scriere & rulare teste | sonnet |

## Resurse comune

- [`shared/rules.md`](shared/rules.md) — reguli generale pentru toți agenții
- [`shared/stack.md`](shared/stack.md) — stack tehnic
- [`CLAUDE.md`](CLAUDE.md) — context proiect pentru Claude Code

## Cum se folosesc agenții

În Claude Code, apelează un agent cu `@nume-agent` (ex: `@rares` pentru content rugby, `@cosmin` pentru cod web).
