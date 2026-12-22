# Exercício 4.1 — API REST de uma aplicação de TODO list (POST/GET/PUT)

**Aluno:** Samuel Mendes da Silva  
**Disciplina:** IDP-TD 2026  
**Framework usado:** FastAPI + Uvicorn

---

## O que esta API faz

API REST que serve de **backend de uma aplicação de TODO list** — gerencia
**tarefas** (`{id, titulo, concluida}`), com armazenamento em memória, rodando em
`http://localhost:8000`. Implementa POST (criar), GET (ler) e
PUT (atualizar), seguindo o contrato do [tutorial 4.1](https://github.com/alexlopespereira/idp_governodigital/blob/main/exercicios/tutorial_4.1.md).

## Estrutura

- [app/main.py](app/main.py) — implementação da API
- [requirements.txt](requirements.txt) — dependências (`fastapi`, `uvicorn`)
- [`.autograde-exercise`](.autograde-exercise) — marcador do autograder (conteúdo: `4.1`)

## Como rodar

```bash
pip install -r requirements.txt
uvicorn app.main:app --port 8000
```

## Como validar

Com a API rodando (recém-reiniciada, store vazio), em outro terminal dentro do repo:

```bash
autograde validar 4.1
```

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| GET | `/health` | liveness — `{"status":"ok"}` |
| POST | `/tarefas` | cria tarefa a partir de `{"titulo": "..."}` |
| GET | `/tarefas/{id}` | lê uma tarefa (404 se não existe) |
| GET | `/tarefas` | lista todas |
| PUT | `/tarefas/{id}` | atualiza `titulo` e `concluida` |

## Decisões de implementação

- **Framework:** FastAPI, o mesmo dos exemplos do tutorial. Ele confere os dados
  de entrada sozinho e gera em `/docs` uma página para testar a API pelo navegador.
- **Armazenamento:** um dicionário em memória (`_tarefas`), em que a chave é o `id`
  e o valor é a tarefa. Assim, uma tarefa é encontrada direto pelo `id`. Os dados
  somem ao reiniciar a API, como o contrato pede.
- **Numeração:** o contador `_proximo_id` começa em 1 e soma 1 a cada POST.
- **Dados de entrada:** dois modelos separados. `TarefaIn` pede só o `titulo`, porque
  toda tarefa nasce com `concluida: false`. `TarefaUpdate` pede `titulo` e
  `concluida`, porque o PUT substitui os dois campos.
- **Tarefa inexistente:** GET e PUT verificam se o `id` existe antes de responder. Se
  não existir, devolvem `404` com a mensagem "Tarefa não encontrada".
- **Códigos de resposta:** `201` ao criar e `200` ao ler ou atualizar.
