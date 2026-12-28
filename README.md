# Calendário de Tarifas — página pública

Página única HTML5 (`index.html` + `dados.json`), visual azul-marinho/amarelo do app,
para publicar em `carlosufr55-dev/calendario-tarifas` com GitHub Pages
(https://carlosufr55-dev.github.io/calendario-tarifas/).

## Dados (honesto)
- Preços reais guardados das buscas na Decolar feitas no app Muse
  `calendario-de-tarifas`, com data/hora da busca em cada calendário:
  - POA → São Paulo, jan/2027 (busca 28/12/2026 10:46, 16 dias com preço)
  - POA → São Paulo, fev/2027 (busca 27/12/2026 19:24, 23 dias, menor R$ 227)
  - São Paulo → POA, jan/2027 (busca 27/12/2026 23:31, 31 dias, menor R$ 301)
- A página NÃO busca ao vivo e diz isso na tela. Rota/mês sem preço guardado
  mostra aviso e WhatsApp do Ribeiro, sem inventar valor.
- Atualizar: regerar `dados.json` a partir do cache do app e dar push no mesmo repo/link.

## Publicação (pendente em 28/12/2026)
A integração GitHub não cria repositório (403 confirmado em 28/12/2026) nem ativa Pages.
Passos na interface web, logado como carlosufr55-dev:
1. Criar repo público `calendario-tarifas` (vazio, sem README).
2. Push de `index.html`, `dados.json` e este `README.md` para `main` pela integração.
3. Settings → Pages → Deploy from a branch → `main` / `(root)`.
4. Verificar https://carlosufr55-dev.github.io/calendario-tarifas/

## Busca ao vivo de qualquer rota (próximo passo)
Publicar o espaço Muse pelo Share link (Biblioteca → menu do cartão → Share link)
ou token grátis de afiliado Travelpayouts + proxy (preços cache 2–7 dias).
