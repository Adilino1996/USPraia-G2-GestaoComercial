# Backups

Pasta destinada às cópias de segurança da base de dados (Atividade 7).

- Por defeito, os ficheiros binários de backup (`.bak`, `.dump`, `.backup`, etc.) **não** são enviados para o Git (ver `.gitignore`), porque podem ser grandes e conter dados.
- Para entregar um backup pequeno da base de dados de teste (só dados fictícios), adicioná-lo explicitamente: `git add -f backups/<ficheiro>`.
- Convenção de nomes: `AAAA-MM-DD_HHMM_<tipo>_gestao_comercial.<ext>` (ex.: `2027-01-15_2200_full_gestao_comercial.bak`).
- Os procedimentos e scripts estão em `sql/07_backup_recuperacao/` e as evidências em `evidencias/atividade_07_backup_recuperacao/`.
