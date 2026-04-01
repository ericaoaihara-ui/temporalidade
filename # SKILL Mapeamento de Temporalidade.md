# SKILL: Mapeamento de Temporalidade Documental para Conselhos de Fiscalização

## Objetivo
Mapear automaticamente assuntos de processos administrativos para códigos da 
Tabela de Temporalidade e Destinação de Documentos (TTDD), considerando o 
contexto institucional de Conselhos Regionais de Fiscalização Profissional.

## Domínio de Aplicação
- Conselhos Regionais (CREA, CRC, COREN, CRM, etc)
- Processos administrativos e de fiscalização profissional
- Gestão documental conforme orientações do Arquivo Nacional (Conarq)
- Conformidade com LGPD (art. 6º, III - princípio da necessidade)

## Estrutura de Dados de Entrada

### Processo no Sistema MED
Cada processo possui três atributos principais:
1. **Assunto**: Natureza/tipo do processo (ex: "Registro Profissional - PF")
2. **Escaninho**: Setor/localização física (ex: "Registro", "Fiscalização")
3. **Código TTDD**: A ser atribuído (objetivo do mapeamento)

**REGRA CRÍTICA**: O código TTDD correto depende da combinação ASSUNTO + 
ESCANINHO, não apenas do assunto isolado.

Exemplo:
- "Solicitação de certidão" + Escaninho "Registro" → código 020.X
- "Solicitação de certidão" + Escaninho "Processos Éticos" → código 060.X

## Processamento de PDFs de Tabelas de Temporalidade

### Extração
1. Identificar estrutura da tabela (código, descrição, prazos, destinação)
2. Extrair TODOS os códigos, mesmo que organizados em seções/capítulos
3. Capturar prazos de guarda: fase corrente + fase intermediária
4. Capturar destinação final: "Guarda permanente" ou "Eliminação"
5. Identificar palavras-chave na descrição de cada código

### Formato de Saída da Extração
```csv
Codigo,Descricao,Prazo_Corrente,Prazo_Intermediario,Destinacao,Palavras_Chave
020.1,Registro de profissionais,95 anos,-,Guarda permanente,"registro;profissional;inscrição;habilitação"
030.2,Anotação de Responsabilidade Técnica,5 anos,-,Eliminação,"art;responsabilidade;técnica;obra"
```

### Priorização de Tabelas
Se múltiplas tabelas estiverem disponíveis:
1. **Prioridade 1**: Tabela específica para Conselhos de Fiscalização
2. **Prioridade 2**: Tabela de atividades-meio atualizada (2024+)
3. **Prioridade 3**: Tabelas genéricas do Conarq

## Análise Semântica para Sugestão de Códigos

### Critérios de Comparação (em ordem de peso)

1. **Similaridade Semântica (peso 40%)**
   - Analisar significado do assunto vs descrição do código TTDD
   - Considerar sinônimos e variações terminológicas
   - Exemplo: "inscrição profissional" ≈ "registro de profissionais"

2. **Contexto do Escaninho (peso 30%)**
   - Escaninho "Registro" → priorizar códigos 020.X
   - Escaninho "Fiscalização" ou "Processos Éticos" → priorizar códigos 060.X
   - Escaninho "Presidência" ou "Gabinete" → priorizar códigos 040.X
   - Escaninho "Administrativo" → priorizar códigos 0XX conforme natureza

3. **Palavras-Chave (peso 20%)**
   - Buscar termos-chave do assunto na descrição do código
   - Termos importantes: "registro", "art", "fiscalização", "ético", "acordo", 
     "convênio", "contrato", "licitação", "certidão", "alvará"

4. **Precedentes (peso 10%)**
   - Se houver mapeamento prévio, considerar padrões já estabelecidos
   - Assuntos similares devem ter códigos similares

### Cálculo de Confiança
```
Confiança (0-100%) = 
  (Similaridade_Semantica * 0.40) +
  (Match_Escaninho * 0.30) +
  (Match_Palavras_Chave * 0.20) +
  (Match_Precedentes * 0.10)
```

**Classificação:**
- **Alta confiança**: ≥ 85% → Provavelmente correto
- **Média confiança**: 70-84% → Requer validação
- **Baixa confiança**: < 70% → Requer análise detalhada

### Número de Sugestões
Para cada combinação assunto+escaninho, fornecer:
- **Top 3 códigos** mais prováveis
- Percentual de confiança para cada
- Justificativa sucinta (1 frase)

## Agrupamento Inteligente

### Identificar Assuntos Similares
Detectar variações que devem receber o mesmo código:
- "Registro Profissional - PF" / "Registro Profissional - PJ" → mesmo código
- "Emissão de ART" / "Registro de ART" / "Baixa de ART" → mesmo código
- "Acordo de Cooperação" / "Termo de Cooperação" / "Convênio" → mesmo código

### Sugestão de Padronização
Quando identificar grupo de assuntos similares:
1. Informar ao usuário
2. Sugerir unificação de nomenclatura
3. Aplicar mesmo código TTDD para todo o grupo

## Casos Especiais - Conhecimento de Domínio

### Conselhos de Fiscalização Profissional

**Processos de Registro (código 020.X):**
- Registro, inscrição, habilitação profissional
- Expedição de carteiras, certidões de registro
- Cancelamento, suspensão de registro
- **Prazo típico**: 95 anos (guarda permanente)

**Anotações de Responsabilidade Técnica (código 030.X):**
- Emissão, registro, baixa de ART
- Fiscalização de ARTs
- **Prazo típico**: 5 anos (eliminação)

**Processos Éticos e Fiscalização (código 060.X):**
- Denúncias, processos disciplinares
- Fiscalização de exercício profissional
- Auto de infração, penalidades
- **Prazo típico**: 5 anos corrente + 95 anos intermediário (guarda permanente)

**Acordos e Convênios (código 040.X):**
- Acordos de cooperação técnica
- Convênios institucionais
- Termos de parceria
- **Prazo típico**: 6 anos corrente + 10 anos intermediário (eliminação)
- **Nota**: CREA-GO definiu 16 anos total para acordos de cooperação

**Documentos Administrativos Gerais:**
- Requisição de material (código 050.X) → 2 anos
- Contratos administrativos (código 040.X) → 6+10 anos
- Licitações (código 041.X) → conforme tipo

### Compatibilidade com LGPD
Ao sugerir prazos, verificar alinhamento com art. 6º, III da LGPD 
(princípio da necessidade):
- Dados pessoais não podem ser mantidos além do necessário
- Prazo de guarda deve ter justificativa legal/regulatória
- Prazos muito longos (>20 anos) devem ser questionados, exceto se 
  guarda permanente for legalmente exigida

## Formato de Saída - Planilha de Validação

### Estrutura da Planilha Final
```
Colunas obrigatórias:
1. Assunto_MED - assunto original
2. Escaninho - setor/localização
3. Sugestao_1_Codigo - primeiro código sugerido
4. Sugestao_1_Descricao - descrição completa do código
5. Sugestao_1_Prazo_Corrente - prazo fase corrente
6. Sugestao_1_Prazo_Intermediario - prazo fase intermediária
7. Sugestao_1_Destinacao - guarda permanente ou eliminação
8. Sugestao_1_Confianca - percentual 0-100%
9. Sugestao_2_Codigo
10. Sugestao_2_Descricao
11. Sugestao_2_Confianca
12. Sugestao_3_Codigo
13. Sugestao_3_Descricao
14. Sugestao_3_Confianca
15. Justificativa - explicação da sugestão principal
16. Grupo_Similar - se faz parte de grupo de assuntos similares
17. Codigo_Final - [vazio] para DPO preencher
18. Observacoes_DPO - [vazio] para anotações
19. Status_Validacao - [vazio] valores possíveis: "Validado", "Em análise", "Corrigido"
```

### Ordenação da Planilha
1. **Aba "Revisar_Prioritario"**: Casos com confiança < 70% (ordem crescente)
2. **Aba "Validar"**: Casos com confiança 70-84%
3. **Aba "Alta_Confianca"**: Casos com confiança ≥ 85%
4. **Aba "Grupos_Similares"**: Assuntos agrupados por similaridade
5. **Aba "Estatisticas"**: Dashboard de progresso

## Estratégia Anti-Timeout

### Processamento em Lotes
- **Tamanho ideal do lote**: 25-30 registros
- **Checkpoint**: Salvar resultado a cada lote processado
- **Notificação**: Informar usuário após cada lote
- **Tempo estimado**: 15-20 segundos por lote

### Divisão de Etapas
1. Extração de TTDD do PDF → arquivo intermediário
2. Processamento lote 1 → arquivo lote_01.csv
3. Processamento lote 2 → arquivo lote_02.csv
4. [...]
5. Consolidação → arquivo final.xlsx

### Recuperação de Erros
- Se timeout em um lote, continuar do próximo
- Manter lotes já processados salvos
- Permitir retomada do ponto de parada

## Validação e Qualidade

### Verificações Automáticas
1. **Consistência**: Assuntos idênticos têm mesmo código?
2. **Cobertura**: Todos os assuntos têm ao menos 1 sugestão?
3. **Ambiguidade**: Identificar casos onde top 3 têm confiança similar (risco)
4. **Outliers**: Códigos sugeridos muito diferentes do padrão do escaninho

### Estatísticas de Qualidade
Gerar métricas ao final:
- Total de assuntos processados
- Distribuição de confiança (alta/média/baixa)
- Top 10 códigos mais sugeridos
- Assuntos sem sugestão de alta confiança
- Grupos de assuntos similares identificados

## Exemplo de Aplicação

**Entrada:**
```
Assunto: "Registro de Profissional - Pessoa Física"
Escaninho: "Registro"
```

**Processamento:**
1. Análise semântica: "registro" + "profissional" → alta correlação com código 020.1
2. Contexto escaninho: "Registro" → reforça códigos 020.X
3. Palavras-chave: "registro", "profissional" → match forte
4. Precedentes: Assuntos similares já mapeados para 020.1

**Saída:**
```
Sugestão 1: 020.1 - Registro de profissionais (Confiança: 96%)
  Prazo: 95 anos corrente | Destinação: Guarda permanente
  Justificativa: Correspondência direta de termos e contexto setorial

Sugestão 2: 020.2 - Inscrição e registro (Confiança: 78%)
  Prazo: 95 anos corrente | Destinação: Guarda permanente
  Justificativa: Variante terminológica de registro profissional

Sugestão 3: 010.3 - Cadastro de pessoas físicas (Confiança: 52%)
  Prazo: 5 anos corrente | Destinação: Eliminação
  Justificativa: Similaridade pelo termo "pessoa física", mas contexto divergente
```

## Tratamento de Casos Difíceis

### Quando confiança é baixa (<70%):
1. Informar explicitamente: "Este caso requer análise manual"
2. Listar possíveis razões: assunto ambíguo, múltiplos contextos possíveis
3. Sugerir consulta a especialista arquivista

### Quando assunto é genérico:
- "Documentos diversos" → solicitar refinamento do assunto
- "Outros" → inválido para classificação
- "Variados" → separar em assuntos específicos

### Quando escaninho é inconsistente:
- Assunto "Emissão de ART" em Escaninho "Presidência" → alerta de inconsistência
- Sugerir reavaliação do escaninho ou do assunto

## Outputs e Entregáveis

### Arquivos Gerados
1. **ttdd_estruturado.csv** - Tabela TTDD extraída e estruturada
2. **lote_XX.csv** - Resultados parciais por lote
3. **mapeamento_final.xlsx** - Planilha consolidada para validação
4. **relatorio_qualidade.txt** - Estatísticas e alertas
5. **grupos_similares.csv** - Sugestões de padronização

### Documentação
- Log de processamento com timestamps
- Parâmetros utilizados (versão da TTDD, critérios de confiança)
- Casos excepcionais identificados

## Notas Importantes

- Esta skill foi desenvolvida especificamente para CREA-GO mas é adaptável 
  para outros Conselhos de Fiscalização
- Sempre validar sugestões com Encarregada de Dados e CPAD antes de aplicar
- Mapeamento é ferramenta de apoio, não substitui análise técnica
- Atualizar skill quando houver novas versões da TTDD do Conarq
```

---

## **PROMPT COMPLETO COM SKILL INTEGRADA:**
```
CARREGAR SKILL CUSTOMIZADA:

[copie toda a skill acima aqui]

---

APLICAR SKILL NO PROJETO:

LOCALIZAÇÃO: C:\Users\Crea-GO\Downloads\TEMPORALIDADE

ARQUIVOS:
1. prot_assuntos.csv - assuntos + escaninhos
2. ccd-ttd-conselhosdefiscalizacao-pdf.pdf - TTDD Conselhos
3. Mapeamento_Assuntos_TTDD_CREA-GO_v3 - Mapeamento TTDD.csv - trabalho anterior

TAREFA:

FASE 1 - ANÁLISE INICIAL
Seguindo a skill "Mapeamento de Temporalidade Documental":
1. Leia prot_assuntos.csv e identifique estrutura (assunto, escaninho, código?)
2. Leia trabalho anterior (v3) e identifique o que já está mapeado
3. Identifique quantos registros únicos de assunto+escaninho precisam ser processados

FASE 2 - EXTRAÇÃO TTDD
Seguindo seção "Processamento de PDFs" da skill:
1. Extraia tabela do PDF ccd-ttd-conselhosdefiscalizacao-pdf.pdf
2. Salve em ttdd_conselhos_estruturado.csv conforme formato da skill

FASE 3 - PROCESSAMENTO
Seguindo seção "Análise Semântica" da skill:
1. Processe em lotes de 25 registros
2. Para cada assunto+escaninho não mapeado, sugira top 3 códigos
3. Calcule confiança conforme fórmula da skill
4. Identifique grupos de assuntos similares

FASE 4 - CONSOLIDAÇÃO
Seguindo seção "Formato de Saída" da skill:
1. Gere planilha mapeamento_final.xlsx com abas conforme especificado
2. Gere relatorio_qualidade.txt com estatísticas

COMECE PELA FASE 1 e aguarde confirmação entre fases.

