# Achilles

**Agente de inteligência artificial generativa como tutor socrático para o desenvolvimento do raciocínio clínico em tendinopatias na formação em cursos da área da saúde.**

Material complementar ao Prêmio Inteligência Artificial e Formação Universitária, Edital nº 1/2026 da Cátedra Luíza de Teodoro (CEA/UFC). Categoria III – Soluções Tecnológicas · Eixo III – IA e Inovação Pedagógica · Área 2 – Ciências da Saúde e da Vida.

## O que é

O Achilles é um GPT personalizado, construído na plataforma ChatGPT (OpenAI), que apoia o raciocínio clínico em tendinopatias. Em vez de entregar respostas prontas, ele organiza a avaliação, devolve perguntas ao usuário, separa hipótese de fato, indica a evidência que sustenta cada recomendação e diz claramente quando a evidência é limitada.

- **Testar o agente:** https://chatgpt.com/g/g-69c324b2c7008191bcc6ffff03429bb1 (requer conta gratuita no ChatGPT)
- **Vídeo demonstrativo (45 s):** https://www.youtube.com/watch?v=NJZ3Pfeq9fQ

## Como funciona

Por se tratar de um GPT, a solução não tem código-fonte convencional. Seus componentes equivalentes são:

| Componente | O que é | Neste repositório |
|---|---|---|
| Instruções de sistema | O texto que define o papel, as regras de segurança e o formato das respostas do agente | [`instrucoes-do-agente.md`](instrucoes-do-agente.md), texto integral |
| Base de conhecimento | 13 publicações científicas (2018–2025) e mais de 45 aulas transcritas (cerca de 20 horas) do Treinamento para tendinopatia - AFTER | [`base-de-conhecimento/sumario-das-aulas.md`](base-de-conhecimento/sumario-das-aulas.md), títulos das aulas |

As publicações científicas foram selecionadas no âmbito do grupo de pesquisa Avaliação, Prevenção e Intervenção das Alterações dos Tendões – Tendon Research Group, do Departamento de Fisioterapia da UFC, certificado no Diretório de Grupos de Pesquisa do CNPq: http://dgp.cnpq.br/dgp/espelhogrupo/2882401873631627

Os artigos e as transcrições das aulas não são redistribuídos aqui, por estarem protegidos por direitos autorais.

## Etapa exploratória

O agente foi usado por 50 fisioterapeutas egressos do Treinamento para tendinopatia - AFTER durante dois meses. Os feedbacks, recebidos de forma espontânea, orientaram ajustes na comunicação técnica e na apresentação de evidências e recursos.

## Equipe e parceria

Desenvolvido no Departamento de Fisioterapia da Universidade Federal do Ceará, em parceria com a Atratis Comunicação Digital. Pela Atratis, a parceria foi conduzida por Felipe Martins de Almeida Ferreira.

## Uso deste material

© 2026 os autores. O conteúdo deste repositório é disponibilizado para avaliação e fins acadêmicos. Uso comercial e redistribuição exigem autorização dos autores.
