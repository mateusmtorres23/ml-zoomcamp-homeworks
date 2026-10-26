# Homework 5 — Deploy de modelos

Base para resolver a atividade de 2026, uma questão por vez. O serviço e o
container usam os arquivos oficiais; nossas respostas ficam em `answers.md`.

## Organização

```text
homework-5/
├── README.md                 # roteiro e comandos para Windows/PowerShell
├── homework.md               # enunciado oficial salvo localmente
├── answers.md                # respostas e evidências, inicialmente pendentes
├── homework.ipynb            # anotações e explicações durante a resolução
├── q3_predict.py             # script a implementar na questão 3
├── payloads/
│   ├── q3.json               # lead da questão 3
│   └── q4.json               # lead das questões 4 e 6
├── predict.py                # API FastAPI oficial: /health e /predict
├── model.py                  # normalização oficial das entradas
├── pipeline.bin              # modelo oficial já treinado
├── feature_defaults.json     # valores de imputação usados pelo modelo
├── model_metadata.json       # metadados e checksums oficiais
├── smoke_test.py             # verificação oficial de inferência local
├── q6_test.py                # cliente HTTP oficial, reutilizável em Q4/Q6
├── Dockerfile                # configuração oficial do container
├── .dockerignore             # exclui ambiente local e anotações do build
├── .python-version           # versão de Python exigida pela atividade
├── pyproject.toml            # dependências do ambiente desta atividade
├── uv.lock                   # lockfile oficial, preservado
└── UPSTREAM.md               # origem e versão dos arquivos copiados
```

O notebook serve para acompanhar o raciocínio. A inferência da Q3 fica em um
script, e a API roda em um processo separado para poder ser empacotada no Docker.
Não é necessário treinar um modelo nem baixar o dataset para esta atividade:
o enunciado pede o uso do artefato congelado fornecido pelo curso.

## Ambiente independente

O projeto da raiz usa Python e dependências diferentes. Execute os comandos
abaixo dentro de `homework-5`, com um ambiente próprio em `homework-5/.venv`.
Não adicione esta pasta como membro de um workspace uv e não regenere o lockfile.

```powershell
cd C:\programming\zoomcamp\homework-5
uv sync --locked
Get-FileHash .\pipeline.bin -Algorithm SHA256
uv run --locked python smoke_test.py
```

O hash esperado consta em `homework.md` e `model_metadata.json`. A preparação
desta pasta verificou os checksums do modelo e dos valores de imputação; a
instalação das dependências e os testes de inferência ficam para a resolução.

O notebook é opcional e contém uma única célula de código vazia. Se o usarmos para
executar inferência, será necessário um kernel deste ambiente, com `ipykernel`
instalado separadamente, sem alterar o `pyproject.toml` ou o `uv.lock` oficiais.

## Sequência de resolução

| Etapa | O que faremos | Arquivos principais |
| --- | --- | --- |
| Q1 | Consultar a versão local do uv; é uma checagem sem nota | `answers.md` |
| Q2 | Conferir a dependência travada no ambiente de referência | `pyproject.toml`, `uv.lock` |
| Q3 | Implementar o carregamento do pickle e a inferência do primeiro lead | `q3_predict.py`, `payloads/q3.json` |
| Q4 | Iniciar a API oficial e consultar o segundo lead | `predict.py`, `q6_test.py` |
| Q5 | Identificar a imagem base declarada no container | `Dockerfile` |
| Q6 | Construir o container e repetir a consulta e o health check | `Dockerfile`, `q6_test.py`, `model_metadata.json` |

Registraremos as probabilidades com três casas decimais em `answers.md`, junto
dos comandos e das evidências. Q1 e Q2 já estão registradas; as demais respostas serão preenchidas durante a resolução.

### Q1 e Q2 — ambiente

```powershell
uv --version
Get-Content .\pyproject.toml
Select-String -Path .\uv.lock -Pattern 'name = "scikit-learn"' -Context 0,3
```

### Q3 — inferência em script

Após implementarmos o script:

```powershell
uv run --locked python q3_predict.py
```

### Q4 — API local

Em um terminal, dentro desta pasta:

```powershell
uv run --locked uvicorn predict:app --host 0.0.0.0 --port 9696
```

Em outro terminal, também dentro desta pasta:

```powershell
uv run --locked python q6_test.py
Invoke-RestMethod -Uri http://localhost:9696/health
```

O cliente oficial `q6_test.py` já envia o lead das questões 4 e 6. Para consultar
diretamente o JSON separado:

```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:9696/predict -ContentType 'application/json' -Body (Get-Content .\payloads\q4.json -Raw)
```

### Q5 e Q6 — container

Leia o Dockerfile para a Q5. Encerre a API local com `Ctrl+C` antes de iniciar o
container, pois ambos usam a porta 9696. Estes comandos pressupõem Docker Desktop
ativo e configurado para containers Linux.

```powershell
Get-Content .\Dockerfile
docker build -t zoomcamp-model:2026-hw5 .
docker run --rm -p 9696:9696 zoomcamp-model:2026-hw5
```

Em outro terminal, repita o cliente e a consulta a `/health` da Q4. Confira
`status`, `model_sha256` e `feature_defaults_sha256` com os metadados locais.

## Referência

[Enunciado original](https://github.com/DataTalksClub/machine-learning-zoomcamp/blob/main/cohorts/2026/homework/05-deployment/homework.md).
Os arquivos oficiais estão identificados em `UPSTREAM.md`. O link relativo para
o dataset no enunciado salvo se refere à estrutura do repositório original.
