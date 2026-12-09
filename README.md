# Cidade Resiliente — Análise de dados de alagamentos no Recife (2020–2024)

Projeto acadêmico da disciplina de **Big Data** do curso de **Sistemas de Informação** da **Uninassau** (Olinda/PE), sob orientação do **Prof. Me. Cloves Rocha** — 2026.

Estudo exploratório sobre os registros de atendimento da Defesa Civil do Recife relacionados a alagamentos, cruzados com dados pluviométricos da APAC e do INMET e com os limites territoriais dos bairros da cidade.

> **Aviso metodológico.** Os registros analisados são **atendimentos da Defesa Civil** (ocorrências, solicitações, monitoramentos e vistorias) e **não** um cadastro de eventos de alagamento confirmados. Nenhum resultado deste repositório deve ser lido como medida direta da incidência real de alagamentos.

---

## 1. Objetivo

Investigar padrões temporais e espaciais associados a alagamentos no Recife a partir de dados públicos, e documentar de forma auditável o processo de seleção e tratamento desses dados.

Perguntas que o projeto procura responder:

1. Quantos registros das bases da Defesa Civil são efetivamente relacionados a alagamentos, e sob que critério?
2. Como esses registros se distribuem ao longo dos anos e entre os bairros?
3. O volume de registros acompanha a chuva medida, ou depende da forma de registrar?
4. O ranking de bairros mais atingidos é estável quando se muda a unidade de contagem?

---

## 2. Estrutura do repositório

```
.
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── notebook/
│   ├── Cidade_Resiliente_Colab_Unico.ipynb            # notebook limpo (rodar este)
│   └── Cidade_Resiliente_Colab_Unico_executado.ipynb  # mesmo notebook com as saídas
├── resultados/
│   ├── figuras/                                       # PNGs usados no artigo
│   └── tabelas/                                       # CSVs gerados pela análise
└── dados/                                             # NÃO versionado (ver seção 4)
```

Os **dados brutos não são versionados** (arquivos de 11 a 15 MB cada, de fontes públicas que podem ser atualizadas). A seção 4 indica o link oficial e a data de acesso de cada arquivo.

---

## 3. Como reproduzir

### Google Colab (recomendado)

1. Abra `notebook/Cidade_Resiliente_Colab_Unico.ipynb` no Google Colab.
2. Crie uma pasta de dados (por exemplo `/content/dados`) e envie para ela **todos** os arquivos listados na seção 4.
3. Ajuste a variável `PASTA_DADOS` na primeira célula.
4. Instale a dependência que não vem no Colab:
   ```python
   !pip install geopandas
   ```
5. Use **Ambiente de execução → Executar tudo**.

### Local

```bash
git clone https://github.com/Breninf/-Cidade_Resiliente.git
cd -Cidade_Resiliente
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
mkdir dados   # e baixe nela os arquivos da seção 4
jupyter notebook notebook/Cidade_Resiliente_Colab_Unico.ipynb
```

As tabelas e figuras são gravadas em `saidas_cidade_resiliente/`.

---

## 4. Dados utilizados

Todos os arquivos devem ficar na mesma pasta (`PASTA_DADOS`), com os nomes originais de download.

### 4.1 Defesa Civil do Recife — registros de atendimento

Conjunto: *Registro de atendimentos da Defesa Civil* — Portal de Dados Abertos da Prefeitura do Recife.
Página do conjunto: <https://dados.recife.pe.gov.br/dataset/registro-de-atendimentos-da-defesa-civil>
Acesso em 01/12/2026 e 08/12/2026.

| Ano | Registros | Recurso |
|---|---:|---|
| 2020 | 70.122 | <https://dados.recife.pe.gov.br/dataset/registro-de-atendimentos-da-defesa-civil/resource/a2e18f69-9d10-4482-8f5f-04bc7bd2e8e7> |
| 2021 | 64.855 | <https://dados.recife.pe.gov.br/dataset/registro-de-atendimentos-da-defesa-civil/resource/3362394d-0b60-4607-8f35-06421f7ce15b> |
| 2022 | 90.425 | <https://dados.recife.pe.gov.br/dataset/registro-de-atendimentos-da-defesa-civil/resource/71967fab-750b-44a9-8a86-405a99eb576c> |
| 2023 | 83.164 | <https://dados.recife.pe.gov.br/dataset/registro-de-atendimentos-da-defesa-civil/resource/0f276561-43c2-4233-a539-cbfdd1b38d16> |
| 2024 | 80.173 | <https://dados.recife.pe.gov.br/dataset/registro-de-atendimentos-da-defesa-civil/resource/bbd37e34-44f7-4c21-a906-e4a2f560a359> |
| **Total** | **388.739** | |

### 4.2 APAC — chuva diária por posto pluviométrico

Monitoramento Pluviométrico da Agência Pernambucana de Águas e Clima.
<http://old.apac.pe.gov.br/meteorologia/monitoramento-pluvio.php> — acesso em 08/12/2026.

O botão de exportação para Excel da página não entrega o arquivo. O procedimento adotado foi **salvar a página renderizada** (`Ctrl+S` → "Página da Web, somente HTML") com a tabela já filtrada, e extrair a tabela do HTML dentro do notebook.

Filtro usado: visualização **diária**, mesorregião **Metropolitana do Recife**, período de 01/01/2020 a 31/12/2024.

### 4.3 INMET — estação automática A301 (Recife)

Dados Históricos do Instituto Nacional de Meteorologia.
<https://portal.inmet.gov.br/dadoshistoricos> — acesso em 08/12/2026.

Arquivos anuais `INMET_NE_PE_A301_RECIFE_*.CSV` de 2020 a 2023. **Não há arquivo da A301 para 2024.**

### 4.4 Limites de bairros

Conjunto *Área urbana* → recurso *Bairros do Recife* (GeoJSON, 94 bairros), Portal de Dados Abertos da Prefeitura do Recife.
<https://dados.recife.pe.gov.br/pt_BR/dataset/area-urbana/resource/5c67ce14-1799-40c4-a37c-9daa04d1761c> — acesso em 08/12/2026.
Licença **ODbL**, que exige atribuição. A coluna com o nome oficial do bairro é `EBAIRRNOMEOF`.

---

## 5. O que o notebook faz

| Etapa | Descrição |
|---|---|
| 1. ETL | Leitura dos cinco anos e recuperação do deslocamento de colunas de 2020 e 2022 |
| 2. Seleção | Separação em Grupo A, Grupo B, base preventiva e base complementar |
| 3. Auditoria | Nulos, duplicatas, dias de varredura em lote e cobertura por ano |
| 4. Sensibilidade | Ranking de bairros em cinco cenários de contagem |
| 5. Chuva | Extração da tabela da APAC, Spearman com defasagem de 0 a 3 dias, acumulado de 3 dias e validação cruzada com o INMET |
| 6. Agrupamento | K-Means por bairro, com a unidade *bairro-dia* |
| 7. Mapas | Junção com o GeoJSON de bairros e geração dos mapas temáticos |

### 5.1 Recuperação das colunas de 2020 e 2022

Nos arquivos de 2020 e 2022 o campo `Regional` não existe e o endereço vem dividido em dois campos, o que desloca o conteúdo em relação ao cabeçalho. A partir da posição 7 (`Bairro`) o layout volta a coincidir. A regra está implementada de forma explícita no notebook, e as colunas originais são preservadas: a recuperação é gravada em campos auxiliares.

Consequência prática: a coluna `Data` original está vazia para 278 registros de 2020, mas a data verdadeira (posição 2) existe em **todos** os 1.230 registros da base candidata. Em compensação, o campo `Regional` se perde em 2020 e 2022, e por isso não é usado na análise dos cinco anos.

### 5.2 Critério de seleção dos registros

**Base candidata — 1.230 registros**

- **Grupo A — evidência direta (233 registros):** alagamentos, imóveis alagados, transbordamento de canais, remoção de famílias de imóveis alagados.
- **Grupo B — evidência operacional (1.190 registros, 997 exclusivos):** monitoramento de setor alagado, vistoria de setor alagado, vistoria de alagado.

Os dois grupos se sobrepõem, por isso a união não é a soma.

**Mantidas separadas:**
- **Base preventiva — 2.839 registros:** orientação "Orientado a Sair do Imóvel em Caso de Chuva".
- **Base complementar — 14 registros:** identificação de setores de risco de alagamento.

Uma orientação preventiva ou um mapeamento de risco não comprovam que houve alagamento, e por isso não entram na base candidata.

### 5.3 Decisões metodológicas registradas

1. Os anos de 2020 e 2022 **não** foram descartados; o deslocamento foi recuperado e documentado.
2. Dados originais preservados; correções em colunas auxiliares.
3. Uma linha **não** equivale a um evento de alagamento.
4. Registros preventivos não são misturados com ocorrências.
5. Valores ausentes não são excluídos automaticamente.
6. Duplicatas **não** são removidas: 243 duplicatas excedentes (397 linhas envolvidas, concentradas em 2020 e 2022) são tratadas por análise de sensibilidade.
7. Concentração de atendimentos não é lida como prova de maior incidência.
8. Não houve processamento distribuído nem em tempo real — o volume útil cabe em memória, e o projeto afirma apenas o que executou.
9. `Ibura de Baixo` foi padronizado como `Ibura` (15 registros), por decisão do grupo; o nome original fica em `Bairro_original`. A regra está na constante `PADRONIZA_BAIRRO`.
10. Empates no ranking são desempatados por ordem alfabética, para que o resultado seja igual em qualquer máquina.

---

## 6. Principais resultados

**Funil dos dados.** 388.739 registros brutos → 1.230 na base candidata (0,32%).

**Desbalanceamento por ano.** 2020 (282) e 2022 (739) concentram 83% da base candidata, e quase tudo nesses anos é Grupo B (operacional). Já 2023 (82) e 2024 (124) são predominantemente Grupo A. Comparar anos pela contagem bruta, portanto, não é seguro: as séries dos dois grupos são analisadas separadamente.

**Varreduras em lote.** Em 2020, 203 dos 282 registros são de um único dia (07/02/2020). Em 2022, a Várzea tem 288 registros concentrados em poucos dias. Isso domina qualquer ranking por contagem bruta.

**Unidade bairro-dia.** Contando cada bairro uma vez por dia, o topo fica estável: entre os cinco cenários testados, de 7 a 8 dos 10 primeiros bairros se repetem. Os oito primeiros aparecem em praticamente todos os cenários — **Areias, Imbiribeira, Caxangá, Várzea, Torrões, Campina do Barreto, São José e Ibura**. O 10.º lugar tem empates.

**Chuva (APAC, posto Codecipe/Santo Amaro, 1.825 dias).** Associação positiva, significativa e **fraca**: ρ de Spearman = 0,12 no mesmo dia e com 1 dia de defasagem, 0,09 com 3 dias, e 0,157 para a chuva acumulada de 3 dias. Nos dias com registro a chuva média foi de 27,7 mm, contra 4,8 mm nos dias sem registro. O caso de 30/05/2022 ilustra o efeito do acumulado: 294 mm nos três dias anteriores.

**2020 × 2022.** 2022 foi o ano mais chuvoso do período (2.706 mm) e 2020 o menos chuvoso (1.509 mm). O volume de registros de 2022 é compatível com a chuva; o de 2020 vem da forma de registrar, não da chuva.

**Validação INMET × APAC.** Em 2020–2021 as duas fontes concordam (ρ = 0,59 com Codecipe/Santo Amaro e 0,64 com Alto da Brasileira; 3.884 mm contra 3.720 mm no período). A A301 do INMET, porém, encerra a série em 11/11/2021, tem a coluna de precipitação 100% vazia em 2022 e 2023 e não possui arquivo em 2024 — por isso o INMET entra apenas como validação, e a APAC é a fonte principal.

**Agrupamento (K-Means, k = 4, silhueta 0,56, 63 bairros).**

| Grupo | Bairros | Perfil |
|---|---:|---|
| Recorrentes de alta frequência | 15 | 7 a 21 dias com registro, em 2 a 4 anos e 4 a 12 meses |
| Recorrentes moderados, com chuva forte | 15 | 2 a 6 dias, 2 a 3 anos; ~87% dos dias com chuva forte |
| Pontuais, com chuva forte | 22 | 1 a 2 dias num único ano, 100% em chuva forte |
| Episódicos, sem chuva forte associada | 11 | 1 a 3 dias, apenas 36% em chuva forte |

"Chuva forte" = acumulado de 3 dias acima de 45,1 mm (percentil 90 da série). A concordância (ARI) entre o agrupamento completo e o feito apenas com o Grupo A é de 0,41 — o resultado é **exploratório**.

---

## 7. Limitações

- Os registros são **atendimentos**, não eventos de alagamento confirmados.
- A distribuição por ano é muito desigual, e a composição Grupo A / Grupo B muda de ano para ano.
- A chuva vem de **um posto** aplicado à cidade inteira, embora a precipitação no Recife varie bastante entre bairros. Dos 10 postos selecionados, apenas 3 retornaram dados; Caxangá e Ibura não retornaram, e o posto da Várzea não tem dados de 2022 a 2024.
- A APAC adverte que os dados são transmitidos automaticamente pelas estações e podem conter erros.
- A série tem apenas 54 datas distintas com registro em cinco anos; a correlação compara dias com registro e dias sem registro.
- O limiar de 45,1 mm é uma escolha dos autores (percentil 90), não um critério oficial.
- Três bairros da base (Iraque, Poço da Panela e "UR 05", 1 registro cada) não têm correspondência no mapa oficial e não aparecem pintados.
- A estabilidade moderada do agrupamento (ARI = 0,41) desaconselha qualquer leitura prescritiva dos clusters.

---

## 8. Autores

Projeto desenvolvido por:

- Alysson Gomes dos Rez
- Breno Felipe Lopes Lorenzo
- Natthan Gonçalves de Andrade
- Matheus Peixoto Langone do Nascimento
- Sabrina Araújo de Lemos
- Vitor Hugo da Silva

Uninassau — Sistemas de Informação — Big Data — Prof. Me. Cloves Rocha — Olinda/PE, 2026.

---

## 9. Licença e atribuição

O **código** deste repositório é distribuído sob a licença indicada no arquivo [LICENSE](LICENSE).

Os **dados** pertencem às suas fontes originais e não são redistribuídos aqui:

- Prefeitura do Recife — Portal de Dados Abertos (atendimentos da Defesa Civil; bairros em GeoJSON, licença **ODbL**, que exige atribuição).
- APAC — Agência Pernambucana de Águas e Clima.
- INMET — Instituto Nacional de Meteorologia.

## 10. Como citar

> REZ, A. G. dos; LORENZO, B. F. L.; ANDRADE, N. G. de; NASCIMENTO, M. P. L. do; LEMOS, S. A. de; SILVA, V. H. da. **Cidade Resiliente: análise exploratória de registros de atendimento relacionados a alagamentos no Recife (2020–2024)**. Olinda: Uninassau, 2026. Disponível em: https://github.com/Breninf/-Cidade_Resiliente. Acesso em: _(data)_.
