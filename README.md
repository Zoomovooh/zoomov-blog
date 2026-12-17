# zoomov-blog

Caixa de entrada dos posts do **Blog Zoomov** — https://zoomov.com.br/blog

## Como funciona
1. A automação (ou qualquer pessoa da equipe) grava um post novo em `posts/<slug>.json` e faz push na branch `main`.
2. O site busca os posts novos sozinho (no máximo 1 vez por hora) ou na hora, quando alguém abre https://zoomov.com.br/blog/sync.
3. O post importado aparece no painel https://zoomov.com.br/blog/painel, onde pode ser editado, agendado ou tirado do ar.

## Regras
- Um arquivo por post. O nome do arquivo é o endereço do post: `posts/como-medir-outdoor.json` vira `zoomov.com.br/blog/como-medir-outdoor`.
- Só letras minúsculas, números e hífens no nome (3 a 120 caracteres).
- O site **nunca sobrescreve** um post que já existe. Depois de importado, correções são feitas no painel, não aqui.
- Apagar um arquivo daqui não tira o post do ar. Para isso, use a lixeira do painel.
- O texto passa por uma limpeza no site: só ficam parágrafos, subtítulos (H2/H3), negrito, itálico, listas, citação, links, tabelas e imagens do próprio site.
- Data futura = post agendado. `"status": "rascunho"` = fica no painel esperando aprovação.
- Imagens: caminhos do próprio site (`/images/...`). Endereço de imagem que não existe no site é trocado pela imagem padrão.

Formato completo: `docs/modelo-post.json`. Guia editorial: documento "blog-zoomov-automacao" no projeto CEO Zoomov.

Repositório público de propósito: o site lê daqui sem nenhuma chave ou senha. Não coloque nada que não possa ser público.
