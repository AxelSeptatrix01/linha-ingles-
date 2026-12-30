# Linha Inglês
Aplicativo web para brasileiros aprenderem inglês com lições curtas.

## Rodar
Abra `index.html` no navegador.

## Publicar no GitHub Pages
Settings > Pages > Deploy from a branch > main / root.

## Novas lições
Edite a lista `LESSONS` em `index.html`.

## Contas online (Supabase)
1. Crie um projeto em supabase.com.
2. No SQL Editor, execute `supabase.sql`.
3. Em `index.html`, preencha `SUPABASE_URL` e `SUPABASE_KEY` com a chave **anon/publishable** (nunca a `service_role`).
4. Em Authentication > URL Configuration, informe o endereço do GitHub Pages em Site URL.
