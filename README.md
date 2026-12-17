# Pilar Proteção – Rodada 03: Painel de acompanhamento

Painel em HTML único (sem dependências externas) com o andamento das igrejas (FCPs) nas 6 etapas do Pilar Proteção:
visão geral, porcentagem por etapa, situação por facilitador(a), etapa em que cada igreja parou e tabela com observações.

## Como publicar (GitHub Pages)

1. Envie estes arquivos para a raiz do repositório.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`.
3. Acesse `https://<usuario>.github.io/<repositorio>/`.

## Como atualizar os dados

Abra o painel e clique em **Carregar nova base (.xlsx)**. Escolha a planilha de acompanhamento
(aba `Report`, cabeçalho `FCPs` na coluna A). A leitura é feita no navegador: a planilha não é enviada a nenhum servidor
e a atualização vale apenas enquanto a página estiver aberta. Ao recarregar, volta a base original embutida no `index.html`.

## Atenção: privacidade

O `index.html` contém a base original (códigos das igrejas, nomes dos facilitadores e observações de acompanhamento).
Use um **repositório privado** e confirme com a equipe responsável antes de publicar. Em repositório público,
essas informações ficam abertas a qualquer pessoa.
