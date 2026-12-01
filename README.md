# Estrutura de Projetos CrewAI

Projeto de exemplo gerado com o [CrewAI](https://crewai.com) para entender a estrutura padrão de uma *crew* (equipe de agentes de IA que colaboram para executar tarefas).

## Pré-requisitos

- Python `>=3.10` e `<3.14`
- [uv](https://docs.astral.sh/uv/) e CLI do CrewAI instalados:

```bash
pip install uv
uv tool install crewai
```

## Comandos

```bash
# 1. Cria o projeto (estrutura de pastas e arquivos)
crewai create crew estrutura_projetos_crewai

# 2. Instala as dependências (dentro da pasta do projeto)
crewai install

# 3. Executa a crew
crewai run
```

> Antes de executar, adicione sua chave de API (ex.: `OPENAI_API_KEY`) no arquivo `.env`.

Sem modificações, a execução gera o arquivo `report.md` na raiz com o resultado de uma pesquisa sobre LLMs.

## Estrutura do projeto

```text
estrutura_projetos_crewai/
├── .env                        # Variáveis de ambiente (chaves de API, modelo)
├── knowledge/
│   └── user_preference.txt     # Base de conhecimento usada pelos agentes
├── src/
│   └── estrutura_projetos_crewai/
│       ├── config/
│       │   ├── agents.yaml     # Definição dos agentes (papel, objetivo, histórico)
│       │   └── tasks.yaml      # Definição das tarefas (descrição, saída esperada, agente)
│       ├── tools/
│       │   └── custom_tool.py  # Ferramentas personalizadas para os agentes
│       ├── crew.py             # Monta a crew: liga agentes, tarefas e processo
│       └── main.py             # Ponto de entrada: inputs e funções run/train/replay/test
├── tests/                      # Testes do projeto
├── pyproject.toml              # Metadados, dependências e scripts do projeto
├── uv.lock                     # Versões travadas das dependências
└── report.md                   # Saída gerada pela execução da crew
```

### Principais arquivos

- **`config/agents.yaml`**: descreve cada agente — seu papel (`role`), objetivo (`goal`) e contexto (`backstory`).
- **`config/tasks.yaml`**: descreve cada tarefa, a saída esperada e qual agente a executa.
- **`crew.py`**: classe que carrega os YAMLs, cria agentes e tarefas e define como a crew é executada (ex.: sequencial).
- **`main.py`**: define os inputs enviados à crew (ex.: o tema da pesquisa) e é chamado pelo `crewai run`.
- **`tools/`**: local para criar ferramentas próprias que os agentes podem usar.
- **`knowledge/`**: arquivos com informações extras que os agentes podem consultar.
- **`.env`**: guarda credenciais; não deve ser versionado.

## Links úteis

- [Documentação do CrewAI](https://docs.crewai.com)
- [Repositório no GitHub](https://github.com/crewAIInc/crewAI)
