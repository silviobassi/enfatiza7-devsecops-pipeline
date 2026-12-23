# Enfatiza7 DevSecOps

## Contexto

- Atualmente tenho um processo de engenharia de software manual e preciso automatizar esse processo com a adoção da
  esteira `DevSecOps` para melhorar a eficiência e a qualidade dos processos. Para tal, devemos criar uma skill. Além
  disso, quero garantir que os processos e suas particularidades sejam claros e consistentes ao longo do ciclo de vida
  do projeto/software. Eles devem minimizar o custo de tokens e evitar leituras desnecessárias para o agente e humanos.
  Deve ser focado em fornecer informações relevantes e concisas para o agente, evitando redundâncias e detalhes
  desnecessários. Com foco em modelos de IA que não tenham raciocínios complexos, ao passo que também deve atender
  modelos mais complexos e inteligentes. Esta skill deve ser focada em `Brainstorming` para discussões e tomadas de
  decisões assertivas.

## Diretrizes

- O processo na fase de Planejamento deve adotar as fases da Engenharia de Requisitos. Documentos e artefatos apenas
  relevantes, devem ser gerados na validação dos requisitos, como User Stories, Doc de requisitos, Casos de Uso,
  Diagramas de Sequência, C4.., diagramas de atividades. São apenas exemplos, o foco é documentação apenas relevante
  para os requisitos, leituras de humanos e agentes;
- O processo deve ter as fases do Software Development Life Cycle (SDLC) e deve ser adaptável a DevSecOps, incluindo
  práticas de segurança e integração contínua. Estas fases devem ser funcionalidades independentes dentro do ciclo, para
  que o engenheiro possa invocá-las. Isto preserva o controle humano sobre o ciclo. Considere para a Engenharia de
  requisitos, no SDLC, cada fase como uma funcionalidade também;
- A skill deve ter uma estrutura clara e organizada com funcionalidades separadas para cada fase do SDLC, permitindo
  fácil navegação e controle/condução do processo pelo Engenheiro de Software;
- A skill deve ser focada em shift-left, promovendo a detecção precoce de problemas e a melhoria contínua do processo.
- A skill deve ser focada em design por segurança primeiro, garantindo que as práticas de segurança sejam incorporadas
  desde o início do ciclo de vida do software;
- A skill deve ser totalmente voltada para `Zero Trust Architecture Cibersecurity`, garantindo que todas as interações e
  acessos sejam verificados e autenticados, minimizando riscos de segurança;
- A skill deve utilizar da linguagem markdown, ser estruturada, tabulada quando aplicável, semanticamente organizada e
  com seções coesas. Deve ser de fácil manutenção e ajustável;

## Diretrizes para memória persistente

- Suas análises devem ser persistidas para que sua memória não se perca;
- Gere docs para estas persistências, pois esses docs serão sua memória para criar a skill quando o comando for dado;
- Abaixo, nas seções: `Documentos que servirão de base para a construção da SKILL` e `Links de Referência` você deve
  analisar de forma indexada, por exemplo:

Neste Link `/home/padre/Courses/PUC/Ciberseguranca_Governanca_Dados/Arquitetura_Ciberseguranca_Zero_Trust/**` consulte,,
analise e persista cada documento analisado, não vá para o próximo documento sem que antes tenha consultado, analisado e
persistido o documento corrente. Desta forma, para cada link, você deve seguir esta regra.

Para `Links de Referência` você deve aplicar a mesma regra acima, seguindo a indexação `1, 2 e depois 3`;

## Restrições

- Quando gerar um artefato ou documentação relevante em forma de texto, o documento não poderá passar de 200 linhas, se
  for necessário mais conteúdo, documentos auxiliares devem ser criados para ser carregados em demanda no documento
  principal.
- Só será permitido os idiomas: Inglês e Português para escrever documentos
- O padrão de escrita dos documentos gerados por padrão pela skill deve ser inglês, salvo se explicitamente o Engenheiro
  chefe solicitar o português;

## Documentos que servirão de base para a construção da SKILL

- `/home/padre/Courses/PUC/Ciberseguranca_Governanca_Dados/Arquitetura_Ciberseguranca_Zero_Trust/**`
- `/home/padre/Courses/PUC/Ciberseguranca_Governanca_Dados/Criptografia_Seguranca_Dados/**`

## Links de referência

1. Consulte frameworks/documentações/padrões Que oferecem os melhores padrões de segurança e práticas recomendadas para
   DevSecOps, como OWASP, NIST, CIS, etc;
2. Consulte frameworks/documentações/padrões que oferecem as melhores práticas de governança de dados e segurança da
   informação, como ISO 27001, COBIT, ITIL, etc;
3. Consulte frameworks/documentações/padrões padrões que oferecem as melhores práticas de Engenharia de Software;
4. Consulte frameworks/documentações/padrões padrões que oferecem as melhores práticas de Gestão de
   Vulnerabilidades... se aplicável;

---

**Considere como relevância para as referências a serem consultadas os frameworks, padrões e normas descritos nas
documentações citadas na seção anterior -> `Documentos que servirão de base para a construção da SKILL`;**

**Se tiver algo desatualizado nas documentações que apontei, considere as atualização dos frameworks, padrões... que
você consultar;**

**Aceito sugestões e recomendações para gaps;**

**Somente o que eu decidir, validar e aprovar, em nossa discussão, deverá ser criado na skill.**

---

## Artefatos/Documentos

**Estes artefatos devem ser gerados na fase de Engenharia de Requisitos (Produzidos para o agente e para humanos) para
implementar o código. Verificar se é necessário alguns destes artefatos ou outros serem gerados em fases distintas O
objetivo é criar artefatos que auxiliem na implementação do software, infraestrutura...**

- Requisitos funcionais e não funcionais.
- Regras de negócio e invariantes.
- Contratos de interfaces.
- Decisões arquiteturais (ADRs).
- Restrições tecnológicas e padrões de código.
- Critérios de aceitação.
- Cenários de testes.
- Exemplos de implementações de referência

### Estrutura de diretórios

Quero uma recomendação de estrutura de diretórios para a skill, considerando que ela deve ser modular e organizada,
permitindo fácil manutenção e evolução. A estrutura deve refletir as fases do SDLC e as funcionalidades da skill,
garantindo que cada fase tenha seus próprios diretórios e arquivos relevantes.