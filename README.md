# Ficha do atendimento gratuito — Projeto Terapêutico Transformar

Ficha de triagem **pública** do atendimento gratuito. É a cópia da ficha do atendimento pago (`fichas`) com:

- **Identidade própria**: paleta menta/azul-céu e faixa no topo (a mesma do `painel-gratuito`), textos "Atendimento Gratuito" e sem valores.
- **Tabelas separadas**: grava em `g_fichas_triagem` / `g_fichas_casal` e lê terapeutas de `g_terapeutas`. O prefixo vem de `TABLE_PREFIX` (padrão `g_`).
- **API pública mínima** (`api/db.js`): só faz 3 coisas, todas sem login.
  1. `select` de `terapeutas`: devolve **apenas campos públicos** (nome, bio, categorias, horários, foto...). Usuário, senha, e-mail, WhatsApp e CRP nunca saem daqui.
  2. `therapistLoad`: só a contagem de pacientes ativos por terapeuta.
  3. `insert` de ficha (`fichas_triagem` ou `fichas_casal`): aceita **somente os campos do formulário**; `status`, `sessoes`, `obs` e `devolutivas` são definidos pelo servidor; o terapeuta escolhido precisa existir; limite de tamanho e de 20 envios por minuto por IP.
  Não existe leitura de fichas, nem atualização, nem exclusão por aqui, e a API não envia cabeçalhos CORS (só o próprio site a usa).

## Onde ver as fichas
No **painel de administrador** (repo `painel`), com o seletor **Gratuito** ligado, e no `painel-gratuito` (terapeutas).

## Publicar (Vercel)
1. Novo projeto na Vercel apontando para este repositório.
2. Variável `DATABASE_URL`: a **mesma** do banco Neon dos outros projetos.
3. `TABLE_PREFIX` só se os outros projetos usarem um prefixo diferente de `g_` (precisa ser igual em todos).
4. As tabelas `g_` são criadas automaticamente no primeiro acesso (cópia da estrutura das tabelas do pago).

## Ao mudar o formulário
Se um campo novo for adicionado ao `index.html`, inclua-o na lista `CAMPOS` de `api/db.js`. Sem isso a API responde 400 ("Campo não permitido") e a ficha não é enviada.

## Termos
O bloco "Termos do Atendimento Gratuito" (em `index.html`, marcado com `RASCUNHO`) foi adaptado dos termos do pago sem valores nem pagamento. **Precisa de revisão da coordenação**: número de sessões do gratuito e regras de falta/reagendamento.
