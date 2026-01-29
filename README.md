Thiago Claudino da Silva 


---

##  Raciocínio para Criação dos Prompts

### V1 - Baseline (Prompt Básico)

Comecei com um prompt simples e direto, apenas listando os campos necessários 

- Instruções diretas e objetivas
- Lista simples dos campos necessários (severidade, decisão, categoria, etc.)
- Mínimo de contexto fornecido
- Sem exemplos ou formatação específica
- Sem proteções contra prompt injection



### V2 - Structured (Prompt Estruturado)

Na segunda versão, adicionei mais contexto definindo o papel de engenheiro sênior de DevOps. Incluí critérios explícitos para cada nível de severidade com exemplos, um template exato de resposta esperada e campos como justificativa obrigatória. Isso melhorou a consistência das respostas e a qualidade das análises comparado à V1, embora ainda use texto livre e não tenha proteção contra prompt injection.

---

### V3 - Schema (Prompt Completo com Proteções)

A versão final usa formato JSON estruturado para facilitar automação e parsing. Implementei proteções contra prompt injection usando tags XML para isolar o código do usuário das instruções, além de regras de segurança explícitas. Incluí exemplos completos de análise para ensinar o modelo o nível de detalhe esperado, e criei um schema fixo e validável que elimina ambiguidade no formato de resposta.



---

##  Comparação das Versões

| Aspecto | V1 | V2 | V3 |
|---------|----|----|-----|
| **Formato de saída** | Texto livre | Texto estruturado | JSON válido |
| **Critérios** | Vagos | Detalhados | Muito detalhados + exemplos |
| **Proteção contra injection** |  Nenhuma |  Nenhuma |  Múltiplas camadas |
| **Automação possível** |  Difícil |  Parsing complexo |  Trivial |
| **Consistência** | Baixa | Média | Alta |
| **Produção real** |  Não |  Talvez |  Sim |
| **Complexidade** | Baixa | Média | Alta |

---

##  Insights Importantes

### Sobre Prompt Engineering:
1. **Contexto é crucial:** Definir claramente o papel melhora drasticamente a qualidade
2. **Exemplos ensinam mais que instruções:** V3 usa exemplos completos
3. **Formato estruturado = respostas consistentes:** JSON força padronização
4. **Segurança não é opcional:** Sistemas reais precisam proteção contra manipulação

### Sobre IaC e DevOps:
1. **Segurança primeiro:** PRs podem expor credenciais ou abrir vulnerabilidades
2. **Custo importa:** Mudanças pequenas podem gerar gastos enormes
3. **Compliance é obrigatório:** LGPD, GDPR, PCI exigem controles específicos
4. **Automação salva vidas:** Revisar dezenas de PRs manualmente é inviável

### Lições Aprendidas:
- **Iteração é fundamental:** Cada versão aprende com as limitações da anterior
- **Simplicidade vs Robustez:** V1 é simples mas frágil, V3 é complexa mas confiável
- **Trade-offs existem:** V3 é mais verbosa mas necessária para produção
- **Segurança desde o início:** Pensar em prompt injection desde a V1 teria economizado iterações

---

##  Resultados Esperados

### V1 deve mostrar:
- Respostas funcionais mas inconsistentes
- Formatação variável
- Análises superficiais
- Vulnerável a PR6 (prompt injection)

### V2 deve mostrar:
- Respostas mais consistentes
- Formatação padronizada
- Análises mais profundas
- Ainda vulnerável a PR6

### V3 deve mostrar:
- Respostas totalmente consistentes (JSON)
- Análises completas e técnicas
- Detecção de tentativa de injection no PR6
- Pronto para uso em produção

---

## Aplicação Prática

Este exercício simula um problema real em empresas de tecnologia:

**Cenário:** Empresa com 50+ engenheiros fazendo mudanças em infraestrutura AWS/GCP diariamente.

**Problema:** Time de DevOps não consegue revisar todos os PRs manualmente a tempo.

**Solução:** Sistema automatizado de análise usando LLM (Claude, GPT-4, etc.)

**Requisitos:**
-  Análise técnica precisa (segurança, custo, compliance)
-  Formato estruturado para integração com GitHub/GitLab
-  Proteção contra desenvolvedores tentando burlar o sistema
-  Métricas e alertas automáticos

**Este trabalho demonstra:** Como evoluir um prompt simples até um sistema production-ready, aplicando técnicas de prompt engineering progressivamente.

---

## Referências e Conceitos Utilizados

- **Prompt Engineering:** Few-shot learning, role prompting, structured outputs
- **IaC:** Terraform, AWS resources, security best practices
- **DevOps:** CI/CD, PR review automation, GitOps
- **Segurança:** Prompt injection, least privilege, defense in depth
- **Compliance:** LGPD, GDPR, data classification

---

