# Trabalho de Estatística Aplicada - Regressão Múltipla

Relatório em **Python + Quarto** utilizando a base **College**, com **Apps** (número de candidaturas recebidas) como variável resposta.

## Integrantes

- Allan
- Vinicius
- Peron

---

## Estrutura do projeto

Mantenha esta estrutura ao compartilhar o projeto:

```text
trabalhoEstatistica/
├── 03_College.csv                         # Base de dados
├── dicionario_variaveis.png               # Dicionário da base
├── ModeloUFCG-main/
│   └── python/
│       ├── relatorio.qmd                  # Relatório principal
│       ├── modeloUFCG.bib                 # Referências bibliográficas
│       ├── orientacoes.tex                # Checklist das exigências
│       ├── requirements.txt               # Dependências Python
│       └── _extensions/modeloufcg/        # Template UFCG (não remover)
└── README.md
```

> **Importante:** não remova a pasta `_extensions/modeloufcg/`, pois ela contém os arquivos responsáveis pela formatação do PDF.

---

# Pré-requisitos

Cada integrante deve possuir instalado:

- Python 3
- Quarto
- Uma distribuição LaTeX (TinyTeX ou TeX Live)

Verifique as instalações:

```powershell
py --version
quarto --version
```

Caso o TinyTeX ainda não esteja instalado:

```powershell
quarto install tinytex
```

---

# Configuração inicial (Windows / PowerShell)

Abra o PowerShell na pasta raiz do projeto e execute:

```powershell
cd .\ModeloUFCG-main\python

py -m venv .venv

.\.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip

python -m pip install -r requirements.txt

Copy-Item ..\..\03_College.csv .\
```

Caso o PowerShell bloqueie a ativação do ambiente virtual:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

.\.venv\Scripts\Activate.ps1
```

---

# Trabalhando no projeto

Sempre que continuar o desenvolvimento:

```powershell
cd .\ModeloUFCG-main\python

.\.venv\Scripts\Activate.ps1
```

O arquivo principal do relatório é:

```text
relatorio.qmd
```

A leitura da base deve ser feita utilizando:

```python
dados = pd.read_csv("03_College.csv")
```

---

# Gerando o PDF

Com o ambiente virtual ativado:

```powershell
quarto render relatorio.qmd --to modeloufcg-pdf
```

O arquivo `relatorio.pdf` será gerado na mesma pasta.

Antes da entrega, verificar:

- Capa;
- Nomes dos integrantes;
- Tabelas;
- Gráficos;
- Referências;
- Formatação.

---

# Divisão das tarefas

## Allan

✅ Parte concluída.

---

## Vinicius

Responsável por concluir:

- Modelo de regressão completo;
- Análise de multicolinearidade (VIF);
- Seleção do modelo final;
- Critérios AIC/BIC;
- Testes estatísticos;
- Interpretação dos resultados.

---

## Peron

Responsável por concluir:

- Diagnóstico dos pressupostos;
- Análise de resíduos;
- Pontos influentes;
- Intervalos de confiança;
- Intervalos de predição;
- Conclusão do relatório.

---

# Trabalho colaborativo (GitHub)

Cada integrante deve trabalhar em sua própria branch.

Exemplo:

```powershell
git checkout -b vinicius

git add .

git commit -m "Implementa análise do modelo"

git push -u origin vinicius
```

Para Peron:

```powershell
git checkout -b peron

git add .

git commit -m "Adiciona diagnóstico e previsões"

git push -u origin peron
```

Após finalizar, as alterações devem ser revisadas e integradas na branch principal.

---

# .gitignore

Não envie o ambiente virtual para o GitHub.

O arquivo `.gitignore` deve conter:

```gitignore
.venv/
__pycache__/
.ipynb-checkpoints/
*.aux
*.log
*.out
*.toc
```

---

# Checklist antes da entrega

- [ ] Os três nomes aparecem na capa.
- [ ] A variável resposta utilizada é `Apps`.
- [ ] A base utilizada é `03_College.csv`.
- [ ] O relatório está completo.
- [ ] Todas as análises estatísticas foram interpretadas.
- [ ] O PDF foi gerado sem erros.
- [ ] O PDF foi revisado visualmente antes da entrega.