# Gomnium skills

Gomlin reads shared agent instructions from this repository. Add it to the Gomlin server configuration under `skill_sources`. The source alias becomes the first part of each skill ID.

```json
{
  "skill_sources": {
    "shared": {
      "repository": "https://github.com/gomnium/skills.git",
      "ref": "main"
    }
  }
}
```

## Add a shared skill

Commit a regular file named `SKILL.md` inside its own folder. Folders can be nested. For example, `development/smoke-test/SKILL.md` would be available as `shared/development/smoke-test` with the configuration above. Assign the ID to a role’s `skills` list or a task in `skills_by_task`. A project-specific skill belongs in the consuming repository at `.skills/<name>/SKILL.md` and uses the ID `project/<name>`.

Run `gomlin-server --check-skills` with the server configuration to validate the catalog and its role bindings. Use `gomlin skills` to list the running server’s catalog. Pin `ref` to a commit when a deployment needs reproducible instructions.

## Documentation

Keep skill bodies out of the documentation build and its search index. Public guides can describe a skill by its ID and purpose. Put maintainer notes in `docs/internal/` when needed.
