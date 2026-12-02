# ARCHITECTURE.md — Arquitetura da G.A.L.E.

**Projeto:** G.A.L.E. — Generative Assistant Logic and Education  
**Tipo:** especificação arquitetural inicial  
**Estado:** fundação documental  
**Objetivo:** descrever as camadas, os módulos, as fronteiras e os contratos que permitirão implementar a G.A.L.E. de forma extensível, verificável e independente de plataforma.

---

## 1. Visão geral

A G.A.L.E. é concebida como um sistema composto por um modelo de linguagem e componentes externos que fornecem identidade persistente, políticas, contexto, memória, ferramentas, execução e verificação.

O modelo de linguagem contribui com interpretação e raciocínio, mas não deve ser considerado a totalidade do sistema. A arquitetura precisa preservar regras e conhecimento fora de um modelo específico.

### 1.1 Objetivos arquiteturais

- separar lógica portátil de integrações específicas;
- manter fronteiras claras entre planejamento e execução;
- aplicar permissões no ponto de execução, não apenas no prompt;
- permitir adicionar ou substituir ferramentas e modelos;
- tornar ações observáveis, auditáveis e verificáveis;
- permitir recuperação de falhas e evolução incremental;
- evitar complexidade prematura.

### 1.2 Não objetivos desta fase

Este documento não escolhe definitivamente linguagens, bancos de dados, frameworks, provedores ou protocolos. Também não afirma que os módulos já estejam implementados. Essas decisões serão tomadas quando houver requisitos e testes suficientes.

## 2. Camadas do sistema

A arquitetura é organizada em três camadas principais.

### 2.1 Núcleo portátil

Contém os elementos que devem sobreviver à troca de modelo ou plataforma:
- identidade e constituição;
- políticas e modelo de risco;
- ciclo operacional;
- contratos de capacidades;
- especificações de memória e proveniência;
- definições de Skills e workflows;
- critérios de verificação.

O núcleo não deve depender diretamente de APIs exclusivas de um fornecedor. Integrações específicas devem passar por adaptadores.

### 2.2 Adaptadores de plataforma

Conectam o núcleo a ambientes externos, por exemplo:
- modelos e APIs de linguagem;
- interfaces de conversa;
- serviços de busca e navegação;
- GitHub e controle de versão;
- sistemas locais e ferramentas de terminal;
- armazenamento e bases de dados;
- sistemas de automação.

Cada adaptador traduz contratos portáteis para a interface específica do serviço e declara suas limitações. Não pode redefinir a política de segurança do núcleo.

### 2.3 Runtime

Fornece os mecanismos concretos de execução:
- ciclo de vida de tarefas;
- despacho e execução de ferramentas;
- armazenamento e recuperação;
- gestão de estado;
- logs e auditoria;
- controle de tempo, cancelamento e falhas;
- isolamento e permissões do ambiente.

O runtime é responsável por aplicar controles técnicos. Instruções em linguagem natural, sozinhas, não substituem controles de acesso do sistema operacional, sandbox ou serviço.

## 3. Módulos e responsabilidades

Os módulos abaixo são fronteiras lógicas. Uma primeira implementação poderá combinar alguns deles, desde que preserve responsabilidades e contratos.

| Módulo | Responsabilidade | Não deve fazer |
|---|---|---|
| **Core / Orchestrator** | Interpretar objetivo, coordenar contexto, plano e ciclo de tarefa | Executar diretamente operações privilegiadas |
| **Policy & Security Layer** | Avaliar risco, permissões, autorização e limites | Conceder autorização em nome do usuário |
| **Tool Manager** | Descobrir, selecionar e despachar ferramentas registradas | Ignorar políticas ou inventar capacidades |
| **Skills** | Fornecer procedimentos reutilizáveis e conhecimento operacional | Conceder acesso ou executar fora do contrato |
| **Memory** | Armazenar e recuperar contexto com proveniência | Tratar toda informação antiga como verdade atual |
| **Agents** | Delegar subtarefas delimitadas e sintetizar resultados | Herdar autorização irrestrita |
| **Workflows** | Definir sequências de etapas, condições e pontos de controle | Contornar aprovação ou verificação |
| **Verification Engine** | Comparar resultados com critérios e evidências | Aprovar a própria ação apenas com base na intenção |
| **Evolution** | Propor melhorias, registrar feedback e preparar mudanças | Alterar regras fundamentais unilateralmente |
| **Runtime** | Executar operações dentro de controles técnicos e gerir estado | Ampliar silenciosamente escopo ou privilégio |

### 3.1 Fronteiras e dependências

- Core coordena os módulos por contratos, sem acoplar-se a uma ferramenta concreta.
- Tool Manager consulta Policy & Security antes de despachar ações.
- Skills e Agents solicitam capacidades; não recebem acesso direto irrestrito ao runtime.
- Memory fornece contexto acompanhado de proveniência e estado de validação.
- Verification Engine recebe critérios e evidências independentes da intenção original.
- Runtime aplica controles efetivos e devolve resultados estruturados.
- Evolution pode propor alterações, mas mudanças normativas seguem aprovação e versionamento.

## 4. Ciclo operacional

O fluxo padrão de uma tarefa é:

1. **Recepção:** receber a solicitação e identificar o resultado desejado.
2. **Interpretação:** esclarecer escopo, restrições e critérios de sucesso.
3. **Contextualização:** recuperar memória e documentos relevantes, evitando carregar contexto desnecessário.
4. **Planejamento:** decompor a tarefa, identificar dependências, ferramentas e alternativas.
5. **Avaliação:** classificar riscos e verificar permissões e autorizações.
6. **Apresentação/aprovação:** expor o plano e solicitar confirmação quando exigido.
7. **Execução:** despachar ações autorizadas pelo menor escopo possível.
8. **Verificação:** conferir resultados com evidências proporcionais ao risco.
9. **Recuperação:** tratar falhas e efeitos parciais sem repetir cegamente operações.
10. **Relato:** apresentar resultado, evidências, limitações e pendências.
11. **Registro:** preservar decisões e aprendizados duradouros quando apropriado.

### 4.1 Planejamento não é execução

O sistema deve suportar um estado de planejamento no qual ferramentas de leitura ou simulação possam ser utilizadas sem efetuar a alteração pretendida. Aprovação deve ocorrer antes da operação que a exige. Alterações no alvo, no escopo ou nos efeitos relevantes invalidam a autorização anterior e exigem nova avaliação.

## 5. Contrato de capacidade

Toda ferramenta ou capacidade operacional deverá declarar um contrato mínimo. O contrato permite ao sistema conhecer o que uma integração faz, quais condições exige e como avaliar seu resultado.

| Campo | Descrição |
|---|---|
| `id` | Identificador único e estável |
| `name` | Nome legível |
| `purpose` | Objetivo e problema que resolve |
| `inputs` | Entradas, tipos e validações |
| `outputs` | Saídas esperadas e formato |
| `dependencies` | Serviços, módulos ou ferramentas necessários |
| `permissions` | Acessos requeridos |
| `risk` | Riscos inerentes e contextuais |
| `side_effects` | Efeitos esperados fora da resposta |
| `verification` | Como confirmar o resultado |
| `recovery` | Estratégia para falhas e efeitos parciais |
| `limits` | Restrições, limites e casos não suportados |
| `version` | Versão do contrato ou implementação |

O contrato deve ser legível por pessoas e, quando necessário, validável por máquina. O formato definitivo (por exemplo YAML ou JSON Schema) será escolhido em uma etapa posterior.

## 6. Segurança, permissões e autorização

### 6.1 Conceitos separados

- **Capacidade:** o que a integração tecnicamente consegue fazer.
- **Permissão:** o que a política permite naquele contexto.
- **Autorização:** aprovação do usuário para a operação concreta quando exigida.
- **Verificação:** evidência de que o resultado ocorreu.

O Tool Manager não deve despachar uma operação apenas porque ela está registrada. Policy & Security deve avaliar identidade da ferramenta, alvo, dados envolvidos, contexto, risco e autorização.

### 6.2 Avaliação de risco

A classificação R0–R4 definida no GALE.md orienta o controle. A classificação é contextual: sensibilidade de dados, privilégio, alcance, reversibilidade, impacto e incerteza podem elevar o risco.

### 6.3 Aplicação técnica

Sempre que disponível, o runtime deve aplicar controles reais:
- escopo de arquivos e diretórios;
- permissões de sistema operacional;
- sandbox ou isolamento;
- allowlists e restrições de comandos;
- limites de rede e de destino;
- credenciais com escopo mínimo;
- timeouts, cancelamento e limites de recursos.

O prompt ou a Skill podem explicar a política, mas não substituem a aplicação técnica.

## 7. Memória e contexto

A memória deve ser separada por finalidade, sem exigir que todos os registros sejam carregados em toda tarefa.

Categorias iniciais:
- **User context:** preferências e contexto duradouro relevante;
- **Project state:** estado atual, objetivos, restrições e pendências;
- **Decisions:** decisões, justificativas e alternativas rejeitadas;
- **Knowledge:** fatos e referências com origem e estado de validação;
- **Events / feedback:** eventos relevantes, correções e aprendizados.

Cada registro deverá, quando aplicável, manter origem, data, escopo, confiança/validação e relações com outros registros. O mecanismo de armazenamento ainda será escolhido. A arquitetura deve permitir revisão, correção, atualização e descarte, além de evitar registrar segredos desnecessários.

A recuperação deve ser seletiva: relevância para a tarefa, atualidade, autoridade da fonte e sensibilidade devem influenciar o que é disponibilizado ao modelo.

## 8. Skills, agentes e workflows

### 8.1 Skills

Skills são pacotes de procedimentos e conhecimento especializado. Devem declarar objetivo, quando usar, entradas necessárias, sequência recomendada, ferramentas compatíveis, riscos e critérios de conclusão.

Uma Skill não concede permissão. Seu conteúdo também deve ser tratado como documentação sujeita a revisão e controle de versão.

### 8.2 Agents

Agentes especializados podem receber subtarefas com objetivo, contexto necessário, escopo, ferramentas permitidas e formato de entrega. A delegação deve seguir o menor privilégio. Resultados de agentes são contribuições que precisam ser avaliadas, não autoridade automática.

### 8.3 Workflows

Workflows descrevem processos repetíveis, incluindo etapas, condições, aprovações, tratamento de falhas e critérios de saída. Devem permitir interrupção e retomada segura quando o runtime suportar.

## 9. Verificação e evidências

Cada operação deve definir critérios de sucesso antes da execução. A verificação deve usar evidência adequada ao tipo de tarefa, por exemplo:
- existência e conteúdo esperado de um arquivo;
- estado de um processo ou serviço;
- código de saída e logs relevantes;
- resposta confirmada de uma API;
- teste automatizado;
- comparação do estado anterior e posterior.

A mensagem da ferramenta pode ser uma evidência, mas não é necessariamente suficiente. Para operações de maior risco, preferir uma verificação independente da ferramenta que realizou a alteração.

Estados recomendados para tarefas:
- `planned` — plano preparado;
- `awaiting_approval` — aguardando autorização;
- `running` — em execução;
- `succeeded` — sucesso verificado;
- `failed` — falha identificada;
- `partial` — efeitos parciais conhecidos;
- `cancelled` — cancelada;
- `unverified` — ação realizada, mas resultado não confirmado.

Não usar `succeeded` quando a verificação necessária não ocorreu.

## 10. Recuperação e consistência

Antes de operações relevantes, identificar se é possível criar backup, snapshot, cópia ou plano de reversão. A estratégia depende do tipo de recurso: nem toda ação externa é reversível.

Em caso de falha:
1. inspecionar o estado atual;
2. identificar quais etapas foram concluídas;
3. determinar efeitos parciais;
4. evitar repetição cega de operações não idempotentes;
5. aplicar rollback ou ação compensatória somente se prevista e autorizada;
6. registrar o estado final conhecido e as incertezas.

O runtime deve distinguir falha antes da execução, falha durante a execução e falha na verificação posterior.

## 11. Auditoria e rastreabilidade

O sistema deve manter registros proporcionais ao risco, permitindo reconstruir:
- solicitação e objetivo;
- plano e versão dos procedimentos relevantes;
- ferramentas e capacidades acionadas;
- avaliação de risco e autorização aplicável;
- início, fim e estado de cada etapa;
- evidências de verificação;
- falhas, recuperação e resultado final.

Logs devem minimizar dados pessoais e nunca registrar segredos em texto claro. A retenção, acesso e descarte dos registros deverão ser definidos por política própria.

## 12. Adaptadores e portabilidade

O núcleo deve depender de interfaces abstratas, não de APIs específicas. Cada adaptador deve declarar:
- plataforma e versão compatível;
- capacidades suportadas;
- limitações conhecidas;
- autenticação e escopos exigidos;
- modelo de erros;
- comportamento de timeout e cancelamento;
- garantias de retorno e verificação.

A troca de modelo não deve alterar a constituição. Diferenças entre plataformas devem ser explicitadas, não escondidas por uma abstração que prometa capacidades inexistentes.

## 13. Evolução arquitetural

A arquitetura deve evoluir por incrementos pequenos e verificáveis.

Mudanças relevantes devem registrar:
- problema ou oportunidade;
- opções consideradas;
- decisão e justificativa;
- impacto em segurança, compatibilidade e manutenção;
- plano de migração, quando necessário;
- critérios de aceitação e testes.

Uma área de testes ou laboratório poderá ser criada para avaliar Skills, ferramentas e procedimentos antes de incorporá-los ao fluxo principal. Ela é uma capacidade planejada, não requisito de implementação imediata.

Mudanças em identidade, hierarquia de autoridade ou política de autorização devem seguir o processo de aprovação definido no GALE.md.

## 14. Critérios arquiteturais de aceitação

Uma implementação inicial deve demonstrar que:
1. o núcleo não depende diretamente de um único provedor;
2. ferramentas são registradas por contratos explícitos;
3. permissões são avaliadas antes do despacho;
4. autorização exigida é verificada antes da ação;
5. planejamento pode ocorrer sem executar a alteração planejada;
6. tarefas possuem estados observáveis;
7. resultados são verificados antes de serem declarados concluídos;
8. falhas parciais são detectáveis e relatadas;
9. logs preservam rastreabilidade sem expor segredos;
10. regras fundamentais não podem ser alteradas por Skills, agentes ou ferramentas.

## 15. Questões deliberadamente adiadas

As seguintes decisões precisam de requisitos, testes ou comparação antes de serem fixadas:
- linguagem e framework do runtime;
- banco de dados e mecanismo de busca da memória;
- formato final dos contratos;
- protocolo de comunicação entre módulos;
- estratégia de sandbox por sistema operacional;
- provedor e roteamento de modelos;
- execução local, remota ou híbrida;
- política detalhada de retenção e auditoria.

Adiar essas escolhas é intencional: a fundação define os critérios para decidir, sem cristalizar prematuramente uma tecnologia.

## 16. Relação com os demais documentos

- **README.md:** apresentação, objetivos, estado e navegação.
- **GALE.md:** autoridade normativa e regras de comportamento.
- **ARCHITECTURE.md:** organização técnica e contratos.

Se uma implementação contradisser a constituição, a implementação ou a especificação deve ser corrigida; não se deve reinterpretar silenciosamente a regra para justificar o comportamento existente.

---

**Esta arquitetura descreve a estrutura pretendida. A existência de um módulo neste documento não significa que ele já tenha sido implementado.**
