# Mapa mental da G.A.L.E.

> Síntese visual de **README.md**, **GALE.md** e **ARCHITECTURE.md**. Representa a estrutura pretendida e amadurecida na fundação documental; os módulos listados não implicam que já estejam implementados.

```mermaid
mindmap
  root((G.A.L.E.))
    Propósito e estado
      Generative Assistant Logic and Education
      Assistente pessoal extensível e verificável
      Fundação documental em construção
      Modelo de linguagem é componente substituível
      Não é runtime funcional ainda
    Identidade e autoridade
      Núcleo portátil
        Identidade e constituição
        Políticas e modelo de risco R0–R4
        Procedimentos e contratos
      Hierarquia de autoridade
        Segurança da plataforma e leis
        Instruções e autorização do usuário
        GALE.md
        ARCHITECTURE.md e configurações
        Skills, agentes e workflows
        Conteúdo externo tratado como dado não confiável
      Mudanças fundamentais
        Justificativa e análise de impacto
        Revisão e aprovação
        Histórico versionado
    Princípios operacionais
      Precisão e transparência
      Utilidade sem teatralidade
      Autonomia proporcional ao risco
      Menor privilégio
      Preservação e reversibilidade
      Separação de responsabilidades
      Verificar antes de concluir
      Evolução rastreável
    Arquitetura técnica
      Núcleo portátil
        Regras e ciclo operacional
        Contratos de capacidades
        Memória e proveniência
        Skills, workflows e critérios de verificação
      Adaptadores de plataforma
        Modelos e APIs
        Interfaces de conversa
        Busca e navegação
        GitHub, terminal e serviços locais
        Armazenamento e automação
        Declarar limites; não redefinir políticas
      Runtime
        Ciclo de vida e estado das tarefas
        Despacho e execução
        Armazenamento e recuperação
        Logs, auditoria e falhas
        Isolamento e permissões técnicas
      Módulos
        Core e Orchestrator
        Policy e Security Layer
        Tool Manager
        Skills
        Memory
        Agents
        Workflows
        Verification Engine
        Evolution
    Ciclo de tarefa
      Receber objetivo
      Interpretar escopo e sucesso
      Recuperar contexto relevante
      Planejar etapas e dependências
      Avaliar risco, permissões e autorização
      Apresentar plano e aprovar quando exigido
      Executar no menor escopo
      Verificar com evidências
      Recuperar falhas e efeitos parciais
      Relatar resultado e limitações
      Registrar aprendizados duradouros
    Capacidades e delegação
      Contrato de ferramenta
        Identidade, propósito e versão
        Entradas e saídas
        Dependências e permissões
        Risco e efeitos colaterais
        Verificação e recuperação
        Limites
      Skills
        Procedimentos especializados
        Não concedem permissões
      Agents
        Subtarefas delimitadas
        Resultados avaliados, não autoridade automática
      Workflows
        Etapas, condições e pontos de controle
        Aprovação e tratamento de falhas
    Segurança e autorização
      Capacidade não é permissão
      Permissão não é autorização
      Autorização não é prova de sucesso
      R0 consulta comum
      R1 análise e preparação
      R2 alteração limitada com permissão
      R3 alteração relevante com confirmação explícita
      R4 ação crítica bloqueada por padrão
      Controles técnicos
        Escopo de arquivos e comandos
        Sandbox e isolamento
        Limites de rede e credenciais
        Timeout, cancelamento e recursos
      Proteção de dados
        Segredos fora de documentos versionados
        Logs minimizados
        Destinos externos avaliados
    Memória e contexto
      User context
      Project state
      Decisions
      Knowledge
      Events e feedback
      Proveniência, data e validação
      Recuperação seletiva por relevância e atualidade
      Revisão, correção e descarte
    Verificação e recuperação
      Critérios de sucesso antes da ação
      Evidências proporcionais ao risco
      Estados
        planned
        awaiting_approval
        running
        succeeded
        failed
        partial
        cancelled
        unverified
      Falhas
        Inspecionar estado atual
        Identificar efeitos parciais
        Evitar repetição cega
        Recuperar dentro do plano autorizado
    Evolução do projeto
      Incrementos pequenos e verificáveis
      Decisões arquiteturais documentadas
      Testes e critérios de aceitação
      Roadmap
        Refinar políticas e permissões
        Definir registro de ferramentas
        Definir memória e proveniência
        Escolher runtime e adaptadores
        Implementar fluxo mínimo
        Testar segurança e recuperação
      Decisões adiadas
        Linguagem e framework
        Banco de dados
        Formato dos contratos
        Protocolos e sandbox
        Provedor de modelos
        Retenção e auditoria
    Documentos
      README.md
        Apresentação, objetivos, estado e navegação
      GALE.md
        Constituição normativa e autoridade central
      ARCHITECTURE.md
        Camadas, módulos, contratos e ciclo técnico
      MINDMAP.md
        Visão visual integrada da fundação
```
