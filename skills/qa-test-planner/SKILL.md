---
name: "qa-test-planner"
description: "Gera planos de teste, cenários BDD (formato CTxx), suítes de regressão, validação contra Figma e bug reports para tarefas de QA."
---

Baseado em davila7/claude-code-templates (skills/ai-research/qa-test-planner), adaptado ao formato de cenários do usuário e ao Azure DevOps.

## Fluxo

1. **Analisar**: ler o card/requisito, identificar regras de negócio, tipos de teste necessários, escopo e prioridades. Se faltar uma regra que muda os cenários, perguntar antes.
2. **Gerar**: produzir o entregável pedido usando os modelos abaixo.
3. **Validar**: conferir completude, rastreabilidade com os critérios de aceite e se cada passo é executável.

## 1. Cenários de teste (padrão)

Só os cenários essenciais para validar a tarefa — cada critério de aceite e regra de negócio coberto, mais os negativos e de borda que realmente podem quebrar. Sem cenários triviais ou redundantes. Formato:

```
CT01 — <Título curto e específico>

Objetivo: <o que este cenário valida e por quê>

Dado <pré-condição / estado inicial>
E <pré-condição adicional, se houver>
Quando <ação do usuário ou evento>
Então <resultado observável>
E <resultado adicional, se houver>

Resultado Esperado:
- <item verificável>
- <item verificável>
```

Regras:
- Numerar CT01, CT02… em sequência.
- Um comportamento por cenário; passos específicos, com dados concretos quando importarem.
- Os cenários viram Test Cases no Azure DevOps Test Plans, vinculados ao card — escrever cada um de forma autônoma, sem depender de outro.
- Cobrir: caminho feliz, validações/negativos relevantes, valores de borda, permissões/perfis e integrações afetadas.

## 2. Plano de teste

```
# Plano de Teste: <Funcionalidade/Release>

## Resumo
- O que está sendo testado, objetivos, riscos principais

## Escopo
**Dentro:** funcionalidades, tipos de teste, plataformas, fluxos
**Fora:** o que não será testado e por quê

## Estratégia
- Tipos: funcional, exploratório, regressão, integração
- Técnicas: positivo/negativo, valor-limite, partição de equivalência

## Ambiente
- Navegadores/dispositivos, massa de dados, ambiente de API

## Critérios de entrada
- Requisitos claros, build no ambiente, massa pronta

## Critérios de saída
- Cenários prioritários executados, sem bugs críticos/altos abertos, regressão ok

## Riscos
| Risco | Probabilidade | Impacto | Mitigação |
```

## 3. Suíte de regressão

| Tipo | Quando | Cobertura |
|---|---|---|
| Smoke | todo deploy | só caminhos críticos |
| Sanity | após hotfix | validação rápida da correção |
| Direcionada | por mudança | áreas afetadas |
| Completa | release | abrangente |

Montagem: (1) identificar caminhos críticos — o que o usuário não pode ficar sem, o que gera receita, o que mexe com dados sensíveis, o que é mais usado; (2) priorizar P0 (sempre), P1 (frequente), P2 (releases); (3) ordem: smoke → P0 → P1/P2 → exploratório. Se o smoke falhar, parar.

Aprovado: todos os P0 passam, sem bug crítico aberto. Bloqueia release: qualquer P0 falho, bug crítico, falha de segurança ou perda de dados.

## 4. Bug report

```
Título: [Funcionalidade] <problema> ao <ação>

Severidade: Crítica | Alta | Média | Baixa
Prioridade: P0 | P1 | P2 | P3
Ambiente: <ambiente, navegador/versão, dispositivo, build, URL>

Passos para reproduzir:
1. ...
2. ...

Resultado esperado: ...
Resultado obtido: ...

Evidências: print, vídeo, erros de console, request/response
Impacto: quem é afetado, frequência, contorno (se houver)
Contexto: card relacionado, é regressão? (sim/não)
```

Severidade: Crítica = sistema fora, perda de dados, segurança, pagamento/login quebrado; Alta = funcionalidade principal quebrada sem contorno; Média = parcial com contorno; Baixa = cosmético ou borda rara.

## 5. Validação contra Figma (quando houver Figma MCP)

1. Obter do Figma as specs do componente: dimensões, cores, tipografia, espaçamentos, raio de borda, estados (default, hover, active, disabled, focus).
2. Comparar com a implementação (DevTools: estilos computados, box model, modo dispositivo).
3. Abrir bug para cada divergência com valor esperado (Figma) x obtido, print e link do componente.

## Anti-padrões

| Evitar | Em vez disso |
|---|---|
| Passos vagos | ação específica + resultado observável |
| Pré-condições faltando | documentar todo o estado inicial |
| Sem massa de dados | indicar os dados ou como gerá-los |
| Título de bug genérico | "[Funcionalidade] problema ao ação" |
| Cenários bobos/redundantes | só o que valida a tarefa |