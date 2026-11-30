# Escopo do Projeto — Feedback Assist (`local_feedbackassist`)

- **Versão do documento:** 1.0
- **Data:** 30/11/2026
- **Autor:** Equipe Feedback Assist
- **Tipo de plugin:** `local_` (proposta; validar com o professor)
- **Compatibilidade alvo:** Moodle 5.2.x
- **PHP mínimo:** 8.3
- **Licença:** GPL v3+

> Biblioteca pessoal de comentários reutilizáveis para professores no Moodle 5.2, com cadastro, pesquisa, filtro, edição, exclusão e cópia manual do texto.

---

## 1. Contextualização e Objetivos

- **Problema:** professores repetem comentários semelhantes durante correções e podem perder tempo procurando textos em arquivos ou anotações diferentes.
- **Solução:** oferecer uma biblioteca no Moodle para cadastrar comentários com título, texto e categoria, pesquisar, filtrar, editar, excluir e reutilizar por cópia manual.
- **Público-alvo:** professores com a capability `local/feedbackassist:manage`; a concessão da permissão será feita pelo administrador do Moodle.
- **Justificativa:** diminuir retrabalho e facilitar a organização de feedbacks. O plugin apoia o professor, mas não corrige atividades nem atribui notas.
- **Distribuição:** projeto acadêmico GPL v3+. Publicação no Moodle Plugins Directory não faz parte da V1.

## 2. Análise de Alternativas (Estado da Arte)

| Solução existente | Tipo | O que faz | Limitação / lacuna |
|---|---|---|---|
| Comentário de feedback na avaliação | Core Moodle | Permite registrar feedback associado à avaliação. | A proposta precisa de uma biblioteca independente para reutilizar textos em diferentes correções. Confirmar no Moodle do laboratório. |
| Rubrica / guia de avaliação | Core Moodle | Organiza avaliação por critérios. | Não equivale necessariamente a uma biblioteca pessoal de comentários reutilizáveis. |
| Grade Me | Plugin de terceiros citado pelo grupo | Foi identificado na apresentação como recurso relacionado à correção. | Recursos e compatibilidade com Moodle 5.2: A VERIFICAR. |
| Structured Feedback | Plugin de terceiros citado pelo grupo | Foi identificado na apresentação como alternativa de feedback estruturado. | Recursos e compatibilidade com Moodle 5.2: A VERIFICAR. |
| AI Feedback Assistant | Plugin/solução de terceiros citado pelo grupo | Foi identificado na apresentação como alternativa com IA. | Recursos e compatibilidade com Moodle 5.2: A VERIFICAR. |
| Arquivos pessoais | Processo manual | Guarda comentários para copiar depois. | Exige organização e busca fora do Moodle. |

- **Diferencial do plugin:** biblioteca privada dentro do Moodle; pesquisa e filtro; reutilização de comentários escritos pelo professor.
- **Veredito (build vs. reuse):** construir uma V1 acadêmica pequena, após comparar os recursos existentes no Moodle 5.2 do laboratório.

## 3. Escopo, Versionamento e Limites

### 3.1. Escopo da V1 (MVP publicável)

- Cadastrar comentário com título, texto e categoria predefinida.
- Listar somente os comentários do usuário autenticado.
- Pesquisar por título e conteúdo.
- Filtrar por categoria.
- Editar e excluir comentários próprios.
- Selecionar e copiar manualmente o texto para usar na correção.

### 3.2. Roadmap futuro (opcional)

| Versão | Funcionalidade | Por que adiar |
|---|---|---|
| V2 | Categorias personalizadas | Aumenta o escopo de interface e validação. |
| V2 | Compartilhamento entre professores | Exige regras de acesso, propriedade e privacidade. |
| V3 | Integração com formulários de avaliação | Exige estudo dos pontos de extensão de cada atividade do Moodle. |
| V3 | Recursos de IA | Exige avaliação pedagógica, segurança e privacidade. |

### 3.3. Fora de escopo (todas as versões da V1)

- Corrigir atividades ou atribuir notas automaticamente.
- Gerar feedback com IA.
- Enviar feedback automaticamente aos estudantes.
- Compartilhar comentários entre professores.
- Guardar dados pessoais ou notas de estudantes.
- Integrar com serviços externos.
- Substituir rubricas, guias de avaliação ou o livro de notas.

## 4. Requisitos Funcionais e Mecânicas

- **RF01 — Criar:** `edit.php` apresenta `\local_feedbackassist\form\comment_form`; título, texto e categoria são obrigatórios.
- **RF02 — Listar:** `index.php` chama `comment_repository::get_comments($USER->id, $search, $category)`.
- **RF03 — Pesquisar:** o repositório procura o termo no título e no texto, sempre limitado ao `userid`.
- **RF04 — Filtrar:** categoria aceita `general`, `positive` ou `improvement`.
- **RF05 — Editar:** `edit.php?id=ID` carrega registro por `id` e `userid`; `update_comment()` repete a verificação de propriedade.
- **RF06 — Excluir:** `delete.php?id=ID` confirma a ação por POST e `require_sesskey()`; `delete_comment()` verifica propriedade.
- **RF07 — Reutilizar:** texto é apresentado em `<textarea readonly>` para seleção e cópia manual.
- **RF08 — Permissão:** todas as páginas exigem login e `local/feedbackassist:manage` no contexto do sistema.
- **RF09 — Validação:** título e texto não podem ficar vazios; título limitado a 255 caracteres.
- **Regra de propriedade:** cada registro pertence ao `userid` que o criou; nenhuma consulta de leitura ou alteração deve operar somente pela chave primária.

## 5. Arquitetura de Dados (Banco)

Tabela `local_feedbackassist_comment` (31 caracteres, abaixo do limite de 53 indicado no modelo).

| Campo | Tipo XMLDB | Regra |
|---|---|---|
| `id` | int(10) | PK, sequence |
| `userid` | int(10) | NOT NULL, proprietário |
| `title` | char(255) | NOT NULL |
| `commenttext` | text | NOT NULL |
| `category` | char(30) | NOT NULL |
| `timecreated` | int(10) | NOT NULL, timestamp |
| `timemodified` | int(10) | NOT NULL, timestamp |

- `db/install.xml` define a tabela e índices para `userid` e `category`.
- Sem chave estrangeira física; propriedade é verificada pela lógica do plugin.
- Não são armazenados dados de estudantes.
- O `userid`, o título, o texto e a categoria são mapeados na Privacy API.

## 6. Estrutura de Diretórios e Arquivos

Marcação: `✅` criado no pacote, ainda não validado no Moodle; `❌` não incluído por não se aplicar à V1.

```text
local_feedbackassist/
├── classes/
│   ├── form/comment_form.php
│   ├── local/comment_repository.php
│   └── privacy/provider.php
├── db/
│   ├── access.php
│   ├── install.xml
│   └── upgrade.php
├── lang/
│   ├── en/local_feedbackassist.php
│   └── pt_br/local_feedbackassist.php
├── templates/
│   ├── delete_confirm.mustache
│   └── index.mustache
├── index.php
├── edit.php
├── delete.php
├── lib.php
├── styles.css
├── version.php
├── README.md
├── CHANGES.md
├── .gitattributes
└── SCOPE.md
```

Todos os arquivos listados foram criados no pacote, mas precisam passar pelas verificações do Moodle Plugin Lab. Não há AMD, Web Services, tarefas agendadas, eventos, backup ou bibliotecas externas na V1.

## 7. Web Services (API AJAX)

**Não se aplica à V1.** As operações são realizadas por páginas do plugin e formulários padrão do Moodle. Não há endpoint AJAX próprio nem arquivo `db/services.php`.

## 8. Interface, Templates e Acessibilidade

- **Biblioteca:** título Feedback Assist, botão Novo comentário, campo de pesquisa, filtro de categoria e cartões de comentários.
- **Cadastro/edição:** formulário Moodle com título, texto e categoria; botões Salvar e Cancelar.
- **Exclusão:** tela de confirmação; operação destrutiva somente por POST com sesskey.
- **Reutilização:** textarea somente leitura; o usuário seleciona e copia o conteúdo.
- **Navegação:** callback `local_feedbackassist_extend_navigation()` em `lib.php` adiciona link para usuários com capability.
- **Templates:** HTML em Mustache; variáveis são escapadas por `{{...}}`.
- **Acessibilidade:** rótulos associados aos campos, botões com texto, navegação por teclado, contraste WCAG AA a validar.
- **Identidade visual:** azul-escuro e turquesa conforme a apresentação; CSS escopado em `.path-local-feedbackassist`.

## 9. Internacionalização — lista inicial de strings

Chaves em ordem alfabética e equivalentes em `lang/en` e `lang/pt_br`.

| Chave | EN | PT-BR |
|---|---|---|
| `allcategories` | All categories | Todas as categorias |
| `cancel` | Cancel | Cancelar |
| `category` | Category | Categoria |
| `categorygeneral` | General | Geral |
| `categoryimprovement` | Needs improvement | Precisa melhorar |
| `categorypositive` | Positive | Positivo |
| `changessaved` | Changes saved. | Alterações salvas. |
| `commentdeleted` | Comment deleted. | Comentário excluído. |
| `commenttext` | Comment | Comentário |
| `confirmdelete` | Are you sure you want to delete this comment | Tem certeza de que deseja excluir este comentário |
| `delete` | Delete | Excluir |
| `deletecomment` | Delete comment | Excluir comentário |
| `edit` | Edit | Editar |
| `editcomment` | Edit comment | Editar comentário |
| `emptylist` | No comments have been saved yet. | Ainda não há comentários cadastrados. |
| `newcomment` | New comment | Novo comentário |
| `pluginname` | Feedback Assist | Feedback Assist |
| `privacy:metadata:category` | The category assigned to the saved comment. | A categoria atribuída ao comentário salvo. |
| `privacy:metadata:comment` | Saved feedback comments and ownership information. | Comentários salvos e informações de propriedade. |
| `privacy:metadata:commenttext` | The text of the saved feedback comment. | O texto do comentário salvo. |
| `privacy:metadata:timecreated` | The time when the comment was created. | A data e hora de criação do comentário. |
| `privacy:metadata:timemodified` | The time when the comment was last modified. | A data e hora da última alteração do comentário. |
| `privacy:metadata:title` | The title of the saved feedback comment. | O título do comentário salvo. |
| `privacy:metadata:userid` | The ID of the user who owns the comment. | O identificador da conta proprietária do comentário. |
| `save` | Save | Salvar |
| `search` | Search | Pesquisar |
| `searchcomments` | Search comments | Pesquisar comentários |
| `title` | Title | Título |

## 10. Bibliotecas de Terceiros (opcional)

**Não se aplica à V1.** Nenhuma biblioteca JS/CSS de terceiros é empacotada; a interface usa recursos do Moodle e Mustache.

## 11. Dependências e Integrações Nativas

- **Dependências soft:** nenhuma.
- **APIs do core usadas:** autenticação (`require_login()`), contexto do sistema (`context_system::instance()`), capabilities (`require_capability()`), DML (`$DB`), formulários (`moodleform`), Mustache (`render_from_template()`), navegação local (`local_feedbackassist_extend_navigation`) e Privacy API.
- **Versão mínima:** Moodle 5.2.0, build `2026042000`; PHP mínimo 8.3.
- **A VERIFICAR:** instalação no Codespace real e concessão da capability ao papel de professor no contexto do sistema.

## 12. Privacidade — Mapa de Dados Pessoais

| Tabela / local | Dados pessoais | Finalidade |
|---|---|---|
| `local_feedbackassist_comment` | `userid` | Identificar o proprietário e isolar a biblioteca |
| `local_feedbackassist_comment` | `title`, `commenttext`, `category` | Guardar os modelos de feedback escritos pelo professor |
| `local_feedbackassist_comment` | `timecreated`, `timemodified` | Registrar criação e alteração |

`classes/privacy/provider.php` implementa metadata provider, plugin provider e core userlist provider. A exportação e exclusão devem ser validadas no Moodle 5.2.

## 13. Checklist de Segurança e Boas Práticas

- [ ] Todas as páginas chamam `require_login()`.
- [ ] Todas as páginas chamam `require_capability()` no contexto do sistema.
- [ ] A exclusão exige POST e `require_sesskey()`.
- [ ] Leituras, edição e exclusão verificam `id` e `userid`.
- [ ] SQL usa placeholders ou métodos DML do Moodle.
- [ ] Dados são renderizados em Mustache com escape padrão.
- [ ] Strings visíveis ficam em arquivos de idioma.
- [ ] `lang/en` e `lang/pt_br` mantêm as mesmas chaves em ordem alfabética.
- [ ] Privacy Provider cobre os dados armazenados.
- [ ] Não há dados de estudantes nem chamadas externas.
- [ ] Executar Moodle Plugin Check e testes antes de marcar como concluído.

## 14. Plano de Testes

- **PHPUnit:** criar, listar, pesquisar, editar e excluir comentários.
- **Isolamento:** dois usuários diferentes não podem visualizar nem alterar registros um do outro.
- **Permissão:** usuário sem capability não acessa as páginas.
- **Sessão:** POST de exclusão sem sesskey deve ser recusado.
- **Validação:** título/texto vazios e título acima do limite.
- **Privacidade:** exportar e excluir dados de usuário; testar listagem de usuários no contexto do sistema.
- **Interface:** biblioteca vazia, biblioteca preenchida, filtro, pesquisa, formulário e confirmação.
- **Homologação:** instalar no Moodle 5.2 do Codespace e executar `plugin-upgrade`, `moodle-phpunit` e `moodle-check`.

## 15. Critérios de Aceite

| ID | Critério | Status |
|---|---|---|
| CA01 | Usuário autorizado acessa a biblioteca pela navegação. | ❌ |
| CA02 | Professor cria comentário pela interface, sem inserção manual no banco. | ❌ |
| CA03 | Pesquisa e filtro retornam somente comentários próprios. | ❌ |
| CA04 | Professor edita e exclui somente comentários próprios. | ❌ |
| CA05 | Texto pode ser selecionado e copiado manualmente. | ❌ |
| CA06 | Usuário sem capability não acessa as páginas. | ❌ |
| CA07 | Privacy API exporta e exclui os dados pessoais. | ❌ |
| CA08 | Instalação e testes passam no Moodle 5.2 do laboratório. | ❌ |

## 16. Roteiro de Implementação (Ordem de Construção)

| Fase | Arquivos | Definition of Done | Status |
|---|---|---|---|
| 1. Infraestrutura | `version.php`, `db/install.xml`, `db/access.php`, `db/upgrade.php` | Instalação cria a tabela e a capability | ❌ |
| 2. Lógica | `classes/local/comment_repository.php`, testes | CRUD e isolamento por usuário passam | ❌ |
| 3. Formulários e telas | `classes/form/comment_form.php`, `index.php`, `edit.php`, `delete.php`, templates | Jornadas de cadastro, edição e exclusão validadas pela UI | ❌ |
| 4. Navegação e visual | `lib.php`, `styles.css`, idiomas | Link aparece somente para usuários autorizados | ❌ |
| 5. Privacidade | `classes/privacy/provider.php` e testes | Exportação e exclusão validadas | ❌ |
| 6. Homologação | README, changelog, testes e plugin check | Critérios de aceite verificados no Moodle 5.2 | ❌ |

## 17. Decisões de Arquitetura e Trade-offs

| Decisão | Justificativa / compromisso |
|---|---|
| Tipo `local_` | Biblioteca de uso geral no site, sem pertencer a uma atividade específica; confirmar com o professor. |
| Biblioteca individual | Evita compartilhamento e simplifica as permissões da V1. |
| Categorias predefinidas | Reduz complexidade; categorias personalizadas ficam para V2. |
| Cópia manual | Evita integração não validada com formulários de avaliação. |
| Sem AJAX/Web Services | Menos código e menos pontos de falha na V1. |
| Sem IA ou serviços externos | Reduz risco de privacidade e dependências. |
| `local_feedbackassist` | Nome técnico provisório; verificar no Moodle Plugins Directory antes de fixar. |

## 18. Histórico do Documento

| Data | Versão doc | Alteração |
|---|---|---|
| 30/11/2026 | 1.0 | Primeira versão do SCOPE do Feedback Assist. |
