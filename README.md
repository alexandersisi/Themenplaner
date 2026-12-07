# Themenplaner

> **Abgelöst (07.12.2026).** Der Themenplaner ist jetzt als **Inspiration-Session** in den TACT Mood-Check integriert:
> Repo [alexandersisi/tact-landing-page](https://github.com/alexandersisi/tact-landing-page), Seite `/themen/<persönlicher-token>`,
> erreichbar über den Button im Mood-Check.
>
> Sobald dort Migration `0015_topics_secure.sql` eingespielt ist, ist die Tabelle `topics` nicht mehr mit dem
> anon-Key erreichbar. Diese Seite (`index.html`) lädt dann keine Themen mehr. Alle Themen und Stimmen bleiben
> erhalten (Sicherung in `topics_backup_0015`).
