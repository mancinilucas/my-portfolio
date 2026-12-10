# DESIGN_SPEC.md

# Design Specification — Lucas Mancini Portfolio

**Versão:** 0.2  
**Status:** Draft — aguardando revisão  
**Projeto:** Portfólio pessoal  
**Referência visual:** Aryan Codes — https://www.aryancodes.tech/

---

## 1. Objetivo

Redesenhar a identidade visual e a apresentação do portfólio pessoal de Lucas Mancini.

O objetivo é construir uma interface com identidade própria, aparência profissional e personalidade visual, evitando padrões excessivamente comuns em portfólios de desenvolvedores e interfaces geradas automaticamente por ferramentas como Lovable e Claude.

O redesign deve preservar a base técnica e as funcionalidades úteis do projeto existente, mas não precisa preservar sua estrutura atual de seções ou sua organização visual.

A prioridade é a experiência visual, a clareza da apresentação profissional e a consistência entre todas as partes da interface.

## 2. Direção visual

### 2.1 Conceito

**Personal Editorial / Organic Editorial**

A direção visual combina:

- Design editorial contemporâneo.
- Paleta orgânica com tons claros e pastéis.
- Composição organizada e hierarquia visual bem definida.
- Cards e blocos com personalidade visual.
- Bordas evidentes e sombras gráficas.
- Uso intencional de espaços negativos.
- Equilíbrio entre apresentação profissional e identidade visual própria.

O resultado deve transmitir profissionalismo e personalidade, sem parecer um site corporativo convencional, uma agência criativa ou uma reprodução de interfaces prontas.

### 2.2 Características desejadas

- Interface predominantemente clara.
- Composição editorial organizada.
- Hierarquia visual evidente.
- Uso intencional de espaços negativos.
- Cards com bordas definidas e cantos moderadamente arredondados.
- Sombras gráficas inspiradas na referência visual.
- Variação de proporções e disposição dos blocos.
- Contraste adequado entre conteúdo, fundo e elementos interativos.
- Consistência visual entre as diferentes seções.

### 2.3 Características a evitar

- Aparência genérica de template de portfólio.
- Layout convencional composto apenas por Hero centralizado, cards uniformes e seções previsíveis.
- Excesso de gradientes.
- Efeitos de glassmorphism.
- Uso indiscriminado de sombras e elementos decorativos.
- Cards excessivamente arredondados.
- Excesso de cores saturadas.
- Ícones genéricos utilizados apenas para preencher espaço.
- Elementos visuais sem função ou justificativa.
- Animações chamativas ou que prejudiquem a leitura.
- Tipografia excessivamente pesada, comprimida ou deformada.

---

## 3. Paleta de cores

### 3.1 Paleta aprovada

A identidade visual utilizará uma combinação orgânica de tons claros, verdes e terrosos.

| Token      | Cor         | Hexadecimal | Aplicação                                |
| ---------- | ----------- | ----------- | ---------------------------------------- |
| Background | Creme       | `#EEECE2`   | Fundo principal                          |
| Foreground | Verde-musgo | `#343B32`   | Texto principal e elementos de contraste |
| Secondary  | Sálvia      | `#A5A98A`   | Superfícies secundárias e detalhes       |
| Accent     | Terracota   | `#B66C54`   | Destaques e elementos interativos        |
| Surface    | Bege        | `#D8C9B5`   | Cards e superfícies complementares       |

Essas cores estão aprovadas como ponto de partida para o primeiro protótipo.

Os códigos deverão ser preservados durante a primeira implementação visual. Eventuais alterações serão realizadas após avaliação do resultado no navegador.

### 3.2 Regras de utilização

- O creme deve ser a principal referência para o fundo da interface.
- O verde-musgo deve garantir contraste e legibilidade.
- A sálvia deve funcionar como cor complementar, sem competir com o conteúdo.
- A terracota deve ser utilizada com moderação, reservada para destaques.
- O bege pode ser utilizado para diferenciar superfícies e blocos.

Não utilizar todas as cores com a mesma intensidade ou proporção.

A interface deve continuar predominantemente clara e visualmente confortável.

### 3.3 Acessibilidade

As combinações de foreground e background deverão ser verificadas quanto ao contraste.

Não presumir que todas as combinações da paleta são acessíveis apenas porque pertencem à mesma identidade visual.

Ajustar luminosidade ou saturação quando necessário, preservando a direção cromática. Qualquer alteração nos códigos-base deverá ser apresentada para aprovação.

---

## 4. Tipografia

### 4.1 Fonte dos títulos

**Manrope**

Manrope será utilizada nos títulos e elementos de destaque.

Aplicações:

- Título principal do Hero.
- Títulos das seções.
- Títulos dos projetos.
- Chamadas e elementos de destaque.

Pesos preferenciais:

- 600 — títulos secundários.
- 700 — títulos principais.

O uso de pesos superiores deverá ser justificado pela composição.

### 4.2 Textos corridos

A tipografia dos textos corridos deverá manter a linha visual discreta e legível observada na referência.

Preferência:

- Preservar a fonte atual do projeto, caso seja visualmente compatível.
- Caso necessário, utilizar uma alternativa semelhante à tipografia de corpo da referência.
- Evitar introduzir uma nova família tipográfica sem necessidade.

A fonte definitiva deverá ser confirmada durante a implementação.

### 4.3 Elementos técnicos e metadados

**IBM Plex Mono** poderá ser utilizada pontualmente em:

- Etiquetas.
- Metadados.
- Pequenas informações técnicas.
- Informações auxiliares.

Seu uso não é obrigatório em todos os componentes. Deve contribuir para a hierarquia visual, sem competir com a tipografia principal.

### 4.4 Restrições tipográficas

- Não deformar fontes horizontal ou verticalmente.
- Não utilizar escalas artificiais para comprimir títulos.
- Evitar títulos excessivamente pesados.
- Não utilizar letter-spacing negativo de maneira indiscriminada.
- Manter legibilidade em diferentes tamanhos de tela.
- Preservar consistência entre títulos de seções.

A tipografia deve contribuir para a personalidade da interface sem dominar excessivamente a composição.

---

## 5. Layout e composição

### 5.1 Estrutura geral

A composição deve seguir uma linguagem editorial.

Características:

- Hierarquia visual clara.
- Alinhamentos consistentes.
- Espaçamento bem definido entre blocos.
- Uso de divisores e linhas quando necessário.
- Distribuição equilibrada entre texto e elementos visuais.
- Cards como elementos de organização do conteúdo.

Não é obrigatório utilizar uma estrutura uniforme em todas as seções.

Diferentes proporções e disposições de cards podem ser utilizadas para criar ritmo visual.

A estrutura definitiva das seções será definida na etapa de arquitetura da informação.

### 5.2 Cards e blocos

Os cards são uma característica importante da referência visual aprovada e deverão ser preservados no primeiro protótipo.

Diretrizes:

- Bordas visíveis e definidas.
- Cantos moderadamente arredondados.
- Sombras gráficas inspiradas na referência.
- Espaçamento interno confortável.
- Boa diferenciação entre conteúdo e superfície.
- Variação de tamanho e proporção conforme a finalidade.
- Consistência entre componentes que possuem funções semelhantes.

As bordas e sombras devem ter presença visual. Não substituir automaticamente esse tratamento por bordas cinzas muito suaves e sombras difusas.

Evitar transformar todos os elementos da página em cards.

Cards devem organizar conteúdo, não funcionar apenas como decoração.

A primeira implementação deverá testar essa linguagem visual antes de propor alterações.

### 5.3 Espaçamento

Utilizar uma escala consistente de espaçamento.

A definição dos valores finais deverá ocorrer durante a implementação dos tokens de design.

Priorizar:

- Separação clara entre seções.
- Espaçamento interno adequado nos cards.
- Distância suficiente entre títulos e conteúdo.
- Alinhamento consistente entre elementos relacionados.

---

## 6. Elementos gráficos

A identidade visual deverá priorizar elementos editoriais e funcionais.

Possíveis recursos:

- Divisores.
- Linhas de contorno.
- Marcadores.
- Elementos geométricos discretos.
- Variações de superfície e fundo.
- Detalhes gráficos que reforcem a composição dos cards.

Não há exigência de utilizar elementos retrô tecnológicos.

Grades técnicas, numeração decorativa, simulações de terminais e interfaces de sistemas operacionais antigos estão suspensas e não devem ser introduzidas como elementos obrigatórios.

Qualquer elemento decorativo deverá ter justificativa visual e respeitar a identidade editorial.

---

## 7. Componentes e interações

### 7.1 Navegação

A navegação deverá acompanhar a linguagem editorial.

Requisitos:

- Estrutura simples e fácil de compreender.
- Boa identificação da seção atual, quando aplicável.
- Comportamento responsivo.
- Links e controles com estados visuais claros.
- Navegação por teclado.

A estrutura definitiva da navegação será definida após a arquitetura da informação.

### 7.2 Botões e links

Botões devem possuir identidade visual consistente com a paleta.

Diretrizes:

- Evitar aparência padrão de componentes shadcn sem personalização.
- Utilizar bordas, cores e estados de interação coerentes com o design.
- Garantir contraste adequado.
- Diferenciar ações primárias e secundárias.
- Preservar estados de hover, focus e active.

Links não devem depender exclusivamente de cores para comunicar interatividade.

### 7.3 Animações

As animações devem ser discretas e funcionais.

Possíveis aplicações:

- Entrada suave de elementos.
- Pequenas transições de hover.
- Feedback visual de interação.
- Revelação gradual de conteúdo.

Evitar:

- Animações longas.
- Movimentos excessivos.
- Parallax sem justificativa.
- Animações que atrasem o acesso ao conteúdo.

Respeitar `prefers-reduced-motion`.

---

## 8. Responsividade

O design deve ser pensado para desktop e dispositivos móveis desde o início.

### Desktop

- Aproveitar o espaço horizontal disponível.
- Manter hierarquia editorial.
- Utilizar diferentes proporções de cards quando apropriado.
- Evitar concentração excessiva de conteúdo em uma única coluna.

### Mobile

- Reorganizar os blocos sem simplesmente reduzir o layout desktop.
- Preservar a hierarquia dos títulos.
- Evitar textos excessivamente grandes.
- Garantir espaçamento adequado.
- Evitar rolagem horizontal.
- Manter navegação e interações acessíveis.

A experiência mobile não deve ser tratada como uma versão secundária do projeto.

---

## 9. Acessibilidade

Requisitos obrigatórios:

- HTML semântico.
- Hierarquia correta de headings.
- Contraste adequado.
- Navegação por teclado.
- Estados de foco visíveis.
- Textos alternativos apropriados para imagens.
- Links e botões com nomes acessíveis.
- Respeito à preferência por movimento reduzido.
- Não utilizar somente cor para transmitir informações.

---

## 10. SEO e metadados

O redesign deverá preservar e corrigir os recursos de SEO existentes.

Verificar:

- Title e meta description.
- Canonical.
- Open Graph.
- Twitter Cards.
- JSON-LD.
- Favicon.
- Manifest.
- Robots.txt.
- URLs reais e definitivas.

Não manter placeholders ou URLs fictícias.

Os metadados devem refletir a identidade e o conteúdo efetivo do portfólio.

---

## 11. Restrições técnicas

O redesign deverá respeitar a estrutura técnica existente, salvo justificativa aprovada.

Diretrizes:

- Preservar React, TypeScript e Vite.
- Não introduzir frameworks ou bibliotecas sem necessidade.
- Não adicionar dependências apenas por conveniência visual.
- Evitar abstrações desnecessárias.
- Reutilizar componentes quando isso simplificar a manutenção.
- Não realizar uma reconstrução técnica completa sem justificativa.
- Preservar funcionalidades existentes que continuem relevantes.
- Corrigir problemas de semântica e acessibilidade identificados na auditoria.

A limpeza de dependências deverá ser realizada somente após a definição dos componentes e da estrutura visual.

---

## 12. O que ainda não está definido

Os seguintes pontos deverão ser resolvidos em etapas posteriores:

1. Arquitetura da informação e ordem das seções.
2. Conteúdo definitivo de cada seção.
3. Composição específica do Hero.
4. Tratamento visual dos projetos.
5. Apresentação da experiência profissional.
6. Comportamento da navegação.
7. Escala definitiva de espaçamentos.
8. Tokens finais de cores e tipografia.
9. Comportamento responsivo detalhado.
10. Necessidade de imagens, ilustrações ou elementos gráficos próprios.

Não inventar decisões para preencher essas lacunas.

---

## 13. Critérios de aprovação visual

O redesign poderá ser considerado visualmente consistente quando:

- A identidade editorial estiver evidente.
- A paleta clara e orgânica estiver aplicada de maneira equilibrada.
- Manrope estiver aplicada aos títulos sem deformações.
- Os cards apresentarem bordas definidas e tratamento visual coerente com a referência.
- As sombras contribuírem para a composição sem excesso.
- A composição não apresentar aparência de template genérico.
- A hierarquia de conteúdo estiver clara.
- Desktop e mobile apresentarem experiências coerentes.
- A interface preservar legibilidade, acessibilidade e funcionalidade.

---

## 14. Referências e decisões aprovadas

### Referência visual

Aryan Codes — https://www.aryancodes.tech/

A referência foi utilizada para identificar preferências relacionadas a:

- Interface clara e pastel.
- Blocos e cards.
- Bordas e sombras.
- Organização visual.
- Composição modular.

Não reproduzir literalmente sua identidade visual.

### Decisões aprovadas

| Item                         | Decisão                                              |
| ---------------------------- | ---------------------------------------------------- |
| Direção visual               | Personal Editorial / Organic Editorial               |
| Estilo predominante          | Portfólio pessoal editorial                          |
| Paleta                       | Creme, verde-musgo, sálvia, terracota e bege         |
| Fonte de títulos             | Manrope                                              |
| Fonte dos textos             | Fonte atual ou similar à referência                  |
| Fonte técnica                | IBM Plex Mono, uso pontual                           |
| Composição                   | Editorial, organizada e baseada em blocos            |
| Cards                        | Bordas definidas e cantos moderadamente arredondados |
| Sombras                      | Gráficas, inspiradas na referência                   |
| Elementos retrô tecnológicos | Suspensos                                            |
| Estrutura das seções         | Aberta a reorganização                               |

**Fim da versão 0.2.**
