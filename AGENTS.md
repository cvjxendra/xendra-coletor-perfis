# Repositório de perfis do Xendra Coletor

Este repositório é auxiliar ao `~/dev/xendramobile`, onde fica o **Xendra Coletor**, app Android de inventário florestal. Aqui ficam os perfis de configuração que o app baixa por código, sem precisar de um novo APK. O código do app, os modelos dos perfis e a ferramenta `ColetorKt/profile-cli` (para gerar e validar perfis) ficam no repositório principal. Para trabalhar no app ou na ferramenta, leia `~/dev/xendramobile/AGENTS.md`.

## Estrutura e distribuição

- As pastas `am/`, `ap/`, `mt/`, `pa/` e `ro/` correspondem a Amazonas, Amapá, Mato Grosso, Pará e Rondônia.
- Cada perfil JSON fica em `<uf>/<CODIGO>.json`: UF minúscula na pasta e código em maiúsculas no nome do arquivo, como `mt/MT002.json`. O caminho faz parte da URL usada pelo app; não mova nem renomeie um perfil publicado sem considerar quem ainda usa o código.
- O remoto `origin` é [`cvjxendra/xendra-coletor-perfis`](https://github.com/cvjxendra/xendra-coletor-perfis). Os perfis são servidos pelo GitHub Pages, por exemplo: `https://cvjxendra.github.io/xendra-coletor-perfis/mt/MT002.json`. Preserve o `.nojekyll`, que desativa o processamento pelo Jekyll.
- Trate o conteúdo como público: não inclua credenciais, segredos ou material que não possa ser publicado.

## Alteração de perfis

**Skill obrigatório — `xendra-perfis-categoria`:** leia `~/.agents/skills/xendra-perfis-categoria/SKILL.md` antes de criar, editar, revisar, validar, explicar ou depurar perfis JSON/XPR ou o comportamento do campo Categoria no Coletor. O skill documenta a diferença entre ocultar o campo, impedir a edição manual e atribuir a categoria automaticamente, além das regras de CAP e do checklist de versionamento e publicação. O modo `NUMERICA_COM_CORES` não oferece cores nem atalhos em produção.

- Ao editar um perfil já publicado **ou distribuído**, incremente `versao` e atualize `updatedDate` para o timestamp Unix atual em **milissegundos**, na mesma alteração.
- Para um perfil novo que o operador confirmou ainda não ter sido publicado nem distribuído, mantenha `versao` em `1` durante os ajustes e atualize `updatedDate` também nessas revisões.
- Antes de publicar, confira o caminho, o código, a validade do JSON e o diff. Consulte o `profile-cli` no repositório principal quando precisar gerar um perfil ou validar sua configuração.

## Utilitários Windows e publicação

Execute os `.bat` a partir da raiz deste repositório:

- `1.bat`: executa `git status -sb` para conferir a branch e o estado da árvore de trabalho.
- `gpush.bat "mensagem do commit"`: adiciona **todas** as mudanças com `git add -A` (inclusive arquivos novos e exclusões), tenta criar o commit com a mensagem informada, executa `git fetch origin` e então `git push --force-with-lease` para o destino configurado. Pode enviar commits locais pendentes mesmo sem criar um novo commit.

Antes de rodar `gpush.bat`, confira a branch, seu destino e todas as alterações locais. O `fetch` não integra commits remotos, e o `--force-with-lease` pode reescrever o histórico remoto; não use o utilitário como se fosse um push comum. Depois de publicar um perfil, confira o JSON na URL do GitHub Pages. Agentes não devem executar `gpush.bat`, `git push` ou `git pull` sem pedido explícito do operador.
