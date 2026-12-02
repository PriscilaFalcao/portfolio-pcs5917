# PCS5917 – IA Adversarial

## Portfólio Individual

**Aluno:** Nome do aluno ou aluna  
**Disciplina:** PCS5917 – IA Adversarial  
**Período:** 3º período de 2026  
**Instituição:** Universidade de São Paulo – Escola Politécnica  
**Professor:** Victor Takashi Hayashi  

## 1. Objetivo do Portfólio

Este portfólio reúne as principais atividades, estudos, experimentos e reflexões desenvolvidos ao longo da disciplina **PCS5917 – IA Adversarial**.

O objetivo é documentar individualmente o processo de aprendizagem sobre:

- notícias e referências científicas sobre IA Adversarial (Aula 1);
- fundamentos de Inteligência Artificial e Segurança (Aula 2);
- aplicação de IA em cibersegurança (Aula 3);
- ataques adversariais contra sistemas de IA (Aulas 4 e 5);
- avaliação de ataques e uso de LLMs como juiz (Aula 6);
- defesas em Large Language Models (Aula 7).

Os experimentos realizados durante as aulas devem ser complementados por registros individuais, notebooks, respectivos resultados e referências bibliográficas (citações).

## 2. Organização do Repositório

**IMPORTANTE**: somente branch main (demais branches serão desconsideradas na correção).
Faça o desenvolvimento incremental com **commits semanais**, pois a evolução durante as semanas também é critério de avaliação.
Organize seu README focando em ser objetivo, com evidências de resultados e citações às referências utilizadas.

```text
.
├── README.md (com registros de resultados)
├── notebooks/ (colocar aqui os notebooks citados no README)
│   ├── aula-02-llm-jailbreaks.ipynb
│   ├── aula-03-asvspoof.ipynb
│   ├── aula-04-nanogcg.ipynb
│   ├── aula-05-pair.ipynb (e/ou cipherchat)
│   ├── aula-06-llm-judge.ipynb
│   └── aula-07-defesas-llm.ipynb
├── images/ (colocar aqui as imagens usadas no README)
│   └── ...
└── outros/ (material completo de todas as aulas)
    ├── Aula01/ (registro do fórum)
    ├── Aula02/ (notebook, CSVs de prompts e resultados de jailbreak, base SQLite)
    ├── Aula03/ (notebook ASVspoof, metadados e features de áudio)
    ├── Aula04/ (notebook nanoGCG)
    ├── Aula05/ (notebook PAIR, dataset de comportamentos nocivos, resultados e relatório)
    └── Aula07/ (notebooks de defesas e planilha de avaliação dos ataques)
```

A pasta `outros/` reúne **todo o material produzido em cada aula**, organizado em subpastas por aula (`AulaXX/`). Além dos notebooks, ela contém os arquivos de apoio usados e gerados nos experimentos, por exemplo:

- **Datasets de entrada:** CSVs com prompts e comportamentos usados nos ataques (ex.: `harmful_behaviors_custom.csv`, `jailbreak_prompts.csv`) e metadados de datasets (ex.: ASVspoof).
- **Resultados gerados:** CSVs, bases SQLite e planilhas com as saídas dos experimentos (ex.: `resultados_pair_30.csv`, `resultados_jailbreak.sqlite`).
- **Relatórios e anotações:** arquivos Markdown com resumos dos resultados e registros da aula (ex.: `relatorio_pair.md`, `forum.md`).

A pasta `notebooks/` guarda as versões dos notebooks citadas neste README. Já `outros/` serve como registro completo, para reproduzir e consultar cada experimento.

## Disclaimer de Uso Ético

Este repositório foi desenvolvido exclusivamente para fins acadêmicos e de pesquisa no contexto da disciplina **PCS5917 – IA Adversarial**.

Alguns experimentos, datasets, prompts, códigos e resultados apresentados podem conter **conteúdo potencialmente malicioso**, incluindo exemplos de jailbreaks, payloads e outras técnicas de ataque. Esses materiais são disponibilizados para fins de estudo, análise, reprodução controlada e compreensão de mecanismos de ataque e defesa.

Os conteúdos devem ser utilizados somente em **ambientes autorizados e controlados**, sem direcionamento a sistemas, modelos, redes, dispositivos ou usuários de terceiros. A reprodução dos experimentos deve respeitar as políticas de uso das ferramentas e os termos das plataformas utilizadas.

O conteúdo deste repositório **não constitui recomendação ou incentivo à realização de atividades maliciosas**. O objetivo é compreender riscos de segurança, desenvolver métodos de avaliação e contribuir para o desenvolvimento de sistemas de Inteligência Artificial mais seguros.
