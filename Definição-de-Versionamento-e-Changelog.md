Este documento estabelece as diretrizes para a numeração de versões e o padrão de escrita de *changelogs* do projeto. O sistema de versionamento é sequencial e adota a versão **1.0.0** como marco de lançamento inicial.

A numeração das versões segue o formato padrão: **[Major].[Minor].[Patch]**

---

## 1. Regras de Incremento da Versão

O nível de versão a ser incrementado é definido pelo tipo de alteração preenchida nas seções do Changelog:

*   **Major (Maior):** Incrementado quando houver qualquer alteração listada que impacte a compatibilidade com versões anteriores, trocas de tecnologias, mudanças estruturais de arquitetura ou na persistência de configurações. *(Zera as posições de Minor e Patch).*
*   **Minor (Menor):** Incrementado quando a seção `New Features` contiver novos itens (e não houver impactos de nível Major). *(Zera a posição de Patch).*
*   **Patch (Correção):** Incrementado quando houver alterações apenas nas seções `Improvements & Adjustments`, `Bug Fixes` ou `Miscellaneous`.

---

## 2. Fluxo e Frequência de Lançamento

* **Entrega Oficial:** As versões formais só serão geradas mediante a consolidação de compilações estáveis do sistema prontas para entrega nas ferramentas de distribuição adotadas.
* **Frequência Estimada:**
  * **Correções (Patch):** Liberadas conforme a necessidade, com ciclo tipicamente semanal.
  * **Melhorias e Novidades (Minor):** Liberadas conforme a necessidade, com ciclo tipicamente mensal.
  * **Grandes alterações (Major):** Liberadas conforme ocorrerem mudanças drásticas por ações de terceiros ou por necessidade própria, sem efetiva regularidade.
* **Agrupamento por Tempo:** Em caso de desenvolvimento ativo onde o intervalo de tempo sem lançamentos seja superior a **3 meses**, o conjunto de versões de patch ou menores acumuladas poderá ser opcionalmente agrupado e publicado como uma nova versão de categoria acima da prevista, de modo a consolidar o volume de entregas.

---

## 3. Modelo de Changelog (Patch Note)

Toda nova liberação deve seguir o modelo abaixo.

```markdown
## Version [Major].[Minor].[Patch] 

### New Features
- [Descreva aqui a nova funcionalidade adicionada]

### Improvements & Adjustments
- [Descreva aqui melhorias em recursos existentes ou ajustes de design/código]

### Bug Fixes
- [Descreva aqui as correções de falhas e bugs resolvidos]

### Miscellaneous
- [Descreva aqui atualizações de dependências, textos, arquivos .TOC ou novos idiomas]
```
---
