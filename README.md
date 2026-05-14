# Sistema de Gestão das Olimpíadas — SGO

## 📌 Sobre o Projeto

O **Sistema de Gestão das Olimpíadas (SGO)** é um projeto de modelagem de software desenvolvido para representar um sistema responsável pelo gerenciamento de competições olímpicas.

O sistema tem como objetivo auxiliar na organização de diferentes aspectos das Olimpíadas, permitindo o controle de competições, inscrições de atletas, alocação de locais, registro de resultados e geração de relatórios de medalhas por país.

Este repositório contém a documentação do projeto e os diagramas UML desenvolvidos com **PlantUML**.

> Observação: este projeto não possui implementação de código-fonte funcional. O foco do trabalho está na modelagem, documentação e representação arquitetural do sistema.

---

## 🎓 Informações Acadêmicas

- **Curso:** Engenharia de Software
- **Disciplina:** Projeto de Software
- **Projeto:** Sistema de Gestão das Olimpíadas — SGO
- **Tipo:** Modelagem UML
- **Ferramenta utilizada:** PlantUML
- **Professor:** [João Paulo Aramuni](https://github.com/joaopauloaramuni)

---

## 👨‍💻 Autores

Desenvolvido por:

- **Gabriel Lacerda**
- **Julia Rocha** — [@jrcfxx](https://github.com/jrcfxx)

---

## 🎯 Objetivo do Sistema

O objetivo do SGO é fornecer uma solução para apoiar a gestão de competições olímpicas, permitindo que usuários autorizados possam organizar os eventos, controlar inscrições, registrar resultados e acompanhar o desempenho dos países participantes.

O sistema foi modelado considerando os seguintes objetivos:

- Cadastrar competições olímpicas;
- Gerenciar atletas e países participantes;
- Inscrever atletas em competições específicas;
- Alocar locais para realização das provas;
- Evitar conflitos de horário nos locais;
- Registrar os resultados das competições;
- Definir classificação dos atletas;
- Associar medalhas aos atletas e países;
- Gerar relatórios de medalhas;
- Disponibilizar consultas para atletas, organizadores e público espectador.

---

## 🧩 Escopo do Sistema

O sistema contempla as principais funcionalidades necessárias para a gestão de competições olímpicas.

### Cadastro de Competições

O sistema permite cadastrar competições com informações como:

- Nome da competição;
- Modalidade;
- Data;
- Horário de início;
- Horário de fim;
- Local;
- Status da competição;
- Lista de atletas inscritos.

### Inscrição de Atletas

O sistema permite que atletas sejam inscritos em competições específicas.

Regras consideradas:

- Um atleta pode participar de várias competições;
- Uma competição pode possuir vários atletas inscritos;
- Cada inscrição relaciona um atleta a uma competição;
- A inscrição também indica o país representado pelo atleta naquela modalidade.

### Alocação de Locais

O sistema permite alocar locais para as competições.

Regras consideradas:

- Um local pode receber várias competições ao longo do evento;
- Um local não pode receber mais de uma competição no mesmo horário;
- O sistema deve verificar conflitos antes de confirmar a alocação;
- A competição precisa estar associada a um local válido.

### Controle de Resultados

Após a realização da competição, o sistema permite registrar o resultado.

Devem ser controladas informações como:

- Competição realizada;
- Atletas classificados;
- Posição de cada atleta;
- Pontuação, quando aplicável;
- Medalha correspondente.

### Relatórios de Medalhas

O sistema permite gerar relatórios de medalhas com base nos resultados registrados.

O relatório apresenta:

- País;
- Quantidade de medalhas de ouro;
- Quantidade de medalhas de prata;
- Quantidade de medalhas de bronze;
- Total de medalhas;
- Desempenho geral dos países.

---

## 👥 Atores do Sistema

Os principais atores identificados no sistema são:

### Administrador

Usuário responsável pela administração geral do sistema.

Principais ações:

- Cadastrar competições;
- Editar competições;
- Cancelar competições;
- Gerenciar países;
- Alocar locais;
- Acompanhar dados gerais do sistema.

### Juiz / Árbitro

Usuário responsável pelo registro e validação dos resultados das competições.

Principais ações:

- Registrar resultados;
- Definir classificação dos atletas;
- Consultar resultados;
- Gerar relatórios de medalhas.

### Atleta

Participante das competições olímpicas.

Principais ações:

- Consultar competições disponíveis;
- Realizar inscrição em competição;
- Cancelar inscrição;
- Consultar resultados.

### Público / Espectador

Usuário externo interessado em acompanhar as competições e seus resultados.

Principais ações:

- Consultar resultados;
- Visualizar relatórios de medalhas;
- Acompanhar o desempenho dos países.

---

## 📖 Histórias de Usuário

### US01 — Cadastrar Competição

**Como** administrador,  
**quero** cadastrar uma competição,  
**para que** ela possa ser organizada e disponibilizada para inscrição dos atletas.

#### Critérios de Aceitação

- O sistema deve permitir informar nome, modalidade, data, horário e local.
- O sistema deve validar os campos obrigatórios.
- O sistema deve impedir cadastro com dados inválidos.
- A competição cadastrada deve ficar disponível no sistema.

---

### US02 — Editar Competição

**Como** administrador,  
**quero** editar uma competição,  
**para que** seja possível corrigir ou atualizar seus dados.

#### Critérios de Aceitação

- O sistema deve permitir selecionar uma competição existente.
- O sistema deve permitir alterar dados como nome, data, horário, modalidade e local.
- O sistema deve verificar se a alteração de horário ou local gera conflito.
- O sistema deve salvar as alterações realizadas.

---

### US03 — Cancelar Competição

**Como** administrador,  
**quero** cancelar uma competição,  
**para que** competições que não irão ocorrer sejam removidas da programação ativa.

#### Critérios de Aceitação

- O sistema deve permitir selecionar uma competição.
- O sistema deve solicitar confirmação antes do cancelamento.
- O sistema deve alterar o status da competição para cancelada.
- O sistema deve impedir novas inscrições em competições canceladas.

---

### US04 — Alocar Local

**Como** administrador,  
**quero** alocar um local para uma competição,  
**para que** a prova tenha um espaço definido para acontecer.

#### Critérios de Aceitação

- O sistema deve permitir selecionar uma competição.
- O sistema deve permitir selecionar um local.
- O sistema deve verificar a disponibilidade do local.
- O sistema deve impedir conflito de horário.
- O sistema deve confirmar a alocação caso não exista conflito.

---

### US05 — Verificar Conflito de Horário

**Como** sistema,  
**quero** verificar se já existe competição cadastrada no mesmo local e horário,  
**para que** não ocorra conflito na alocação dos locais.

#### Critérios de Aceitação

- O sistema deve consultar as competições já cadastradas.
- O sistema deve comparar local, data e horário.
- O sistema deve bloquear alocação em caso de conflito.
- O sistema deve permitir alocação quando o local estiver disponível.

---

### US06 — Gerenciar Países

**Como** administrador,  
**quero** gerenciar os países participantes,  
**para que** atletas e medalhas sejam corretamente associados aos seus países.

#### Critérios de Aceitação

- O sistema deve permitir cadastrar países.
- O sistema deve permitir consultar países.
- O sistema deve associar atletas aos seus respectivos países.
- O sistema deve utilizar os países nos relatórios de medalhas.

---

### US07 — Gerar Relatório de Medalhas

**Como** juiz, árbitro ou administrador,  
**quero** gerar relatórios de medalhas,  
**para que** seja possível acompanhar o desempenho dos países participantes.

#### Critérios de Aceitação

- O sistema deve contabilizar medalhas de ouro, prata e bronze.
- O sistema deve agrupar medalhas por país.
- O sistema deve calcular o total de medalhas.
- O relatório deve considerar apenas resultados registrados.
- O sistema deve permitir exportação do relatório, quando necessário.

---

### US08 — Inscrever Atleta em Competição

**Como** atleta,  
**quero** me inscrever em uma competição disponível,  
**para que** eu possa participar de uma modalidade olímpica.

#### Critérios de Aceitação

- O sistema deve listar competições disponíveis.
- O sistema deve permitir selecionar uma competição.
- O sistema deve registrar a inscrição do atleta.
- O sistema deve impedir inscrições duplicadas.
- O sistema deve associar a inscrição ao país representado pelo atleta.

---

### US09 — Cancelar Inscrição

**Como** atleta,  
**quero** cancelar minha inscrição em uma competição,  
**para que** eu possa deixar de participar da modalidade.

#### Critérios de Aceitação

- O sistema deve permitir selecionar uma inscrição ativa.
- O sistema deve solicitar confirmação antes do cancelamento.
- O sistema deve cancelar a inscrição selecionada.
- O atleta não deve mais aparecer como inscrito na competição.

---

### US10 — Consultar Competições Disponíveis

**Como** atleta,  
**quero** consultar as competições disponíveis,  
**para que** eu possa escolher em quais modalidades desejo participar.

#### Critérios de Aceitação

- O sistema deve listar competições cadastradas.
- O sistema deve exibir modalidade, data, horário e local.
- O sistema deve ocultar ou sinalizar competições canceladas.
- O sistema deve permitir visualizar detalhes da competição.

---

### US11 — Consultar Resultados

**Como** atleta, juiz, administrador ou espectador,  
**quero** consultar os resultados das competições,  
**para que** eu possa acompanhar a classificação dos atletas.

#### Critérios de Aceitação

- O sistema deve permitir selecionar uma competição.
- O sistema deve exibir a classificação dos atletas.
- O sistema deve mostrar medalhas atribuídas.
- O sistema deve apresentar o país representado por cada atleta.

---

### US12 — Registrar Resultados

**Como** juiz ou árbitro,  
**quero** registrar os resultados de uma competição,  
**para que** os vencedores e classificados sejam armazenados no sistema.

#### Critérios de Aceitação

- O sistema deve permitir selecionar uma competição realizada.
- O sistema deve permitir informar a classificação dos atletas.
- O sistema deve registrar primeiro, segundo e terceiro colocados.
- O sistema deve associar medalhas aos atletas classificados.
- O sistema deve salvar o resultado da competição.

---

### US13 — Definir Classificação

**Como** juiz ou árbitro,  
**quero** definir a classificação dos atletas em uma competição,  
**para que** o sistema possa atribuir corretamente as medalhas.

#### Critérios de Aceitação

- O sistema deve permitir informar a posição dos atletas.
- O sistema deve associar ouro ao primeiro colocado.
- O sistema deve associar prata ao segundo colocado.
- O sistema deve associar bronze ao terceiro colocado.
- Os demais atletas devem ficar sem medalha.

---

## 🧠 Regras de Negócio

### RN01 — Cadastro de Competição

Toda competição deve possuir modalidade, data, horário de início, horário de fim, local e status.

---

### RN02 — Inscrição de Atletas

Um atleta pode participar de várias competições, desde que esteja devidamente inscrito em cada uma delas.

---

### RN03 — Representação por País

Cada atleta deve estar associado a um país. Na inscrição, deve ser identificado o país representado pelo atleta naquela modalidade.

---

### RN04 — Restrição de Local

Um local não pode receber duas competições no mesmo intervalo de horário.

---

### RN05 — Verificação de Conflito

Antes de alocar um local para uma competição, o sistema deve verificar se já existe outra competição cadastrada no mesmo local, data e horário.

---

### RN06 — Status da Competição

Uma competição pode possuir os seguintes status:

- Agendada;
- Em andamento;
- Concluída;
- Cancelada.

---

### RN07 — Registro de Resultado

Cada competição deve possuir, no máximo, um resultado oficial.

---

### RN08 — Classificação dos Atletas

O resultado de uma competição deve conter a classificação dos atletas participantes.

---

### RN09 — Distribuição de Medalhas

As medalhas devem ser atribuídas de acordo com a classificação:

- 1º colocado: ouro;
- 2º colocado: prata;
- 3º colocado: bronze;
- Demais posições: sem medalha.

---

### RN10 — Relatório de Medalhas

O relatório de medalhas deve considerar os resultados cadastrados e agrupar as medalhas por país.

---

## 🏗️ Visão Geral da Arquitetura

O Sistema de Gestão das Olimpíadas foi modelado considerando uma arquitetura em camadas e modularizada.

A arquitetura separa responsabilidades de:

- Apresentação;
- Regras de negócio;
- Persistência;
- Infraestrutura;
- Serviços de suporte.

A solução proposta considera diferentes formas de acesso ao sistema, incluindo portal web, aplicativo mobile e interface específica para juiz ou árbitro.

As requisições dos usuários passam por um ponto de entrada central, representado pelo API Gateway, que direciona as chamadas para os módulos internos do backend.

O backend é dividido em módulos de negócio, como:

- Competições;
- Inscrições;
- Alocação de locais;
- Resultados;
- Relatórios;
- Países;
- Autenticação.

A persistência dos dados é realizada em banco de dados relacional, com uso de cache, armazenamento de arquivos, fila de mensagens e serviços de notificação para complementar a arquitetura.

---

## 🧱 Modelagem UML

O SGO foi modelado com diferentes visões UML, contemplando casos de uso, classes, organização em pacotes, componentes e implantação. Neste repositório estão versionados os diagramas abaixo, com fonte PlantUML em [`codigos/`](codigos/) e imagens exportadas em [`imagens/`](imagens/).

| Diagrama | Imagem | PlantUML |
|----------|--------|----------|
| Caso de uso | [`imagens/diagrama-de-caso-de-uso.png`](imagens/diagrama-de-caso-de-uso.png) | [`codigos/diagrama-de-caso-de-uso.puml`](codigos/diagrama-de-caso-de-uso.puml) |
| Classes | [`imagens/diagrama-de-classes.png`](imagens/diagrama-de-classes.png) | [`codigos/diagrama-de-classes.puml`](codigos/diagrama-de-classes.puml) |
| Pacotes | [`imagens/diagrama-de-pacotes.png`](imagens/diagrama-de-pacotes.png) | [`codigos/diagrama-de-pacotes.puml`](codigos/diagrama-de-pacotes.puml) |
| Componentes | [`imagens/diagrama-de-componentes.png`](imagens/diagrama-de-componentes.png) | [`codigos/diagrama-de-componentes.puml`](codigos/diagrama-de-componentes.puml) |
| Implantação | [`imagens/diagrama-de-implantacao.png`](imagens/diagrama-de-implantacao.png) | [`codigos/diagrama-de-implantacao.puml`](codigos/diagrama-de-implantacao.puml) |

---

### Diagrama de caso de uso

O diagrama de caso de uso representa as principais funcionalidades do sistema e a interação dos atores com essas funcionalidades.

**Atores:** Administrador; Juiz / Árbitro; Atleta; Público / Espectador.

**Casos de uso (resumo):** cadastrar, editar e cancelar competição; alocar local; verificar conflito de horário; gerenciar países; inscrever atleta e cancelar inscrição; consultar competições disponíveis; registrar resultados; definir classificação; consultar resultados; gerar relatório de medalhas.

<img src="imagens/diagrama-de-caso-de-uso.png" alt="Diagrama de caso de uso do SGO" width="900"/>

**Arquivo PlantUML:** [`codigos/diagrama-de-caso-de-uso.puml`](codigos/diagrama-de-caso-de-uso.puml)

---

### Diagrama de classes

O diagrama de classes descreve entidades como país, atleta, modalidade, competição, local, inscrição, resultado, classificação e medalha, além dos enums `TipoMedalha` e `StatusCompeticao` e os relacionamentos entre elas.

<img src="imagens/diagrama-de-classes.png" alt="Diagrama de classes do SGO" width="900"/>

**Arquivo PlantUML:** [`codigos/diagrama-de-classes.puml`](codigos/diagrama-de-classes.puml)

---

### Diagrama de pacotes

O diagrama de pacotes organiza o sistema em camadas, separando apresentação, negócio, persistência e infraestrutura.

<img src="imagens/diagrama-de-pacotes.png" alt="Diagrama de pacotes do SGO" width="900"/>

**Arquivo PlantUML:** [`codigos/diagrama-de-pacotes.puml`](codigos/diagrama-de-pacotes.puml)

---

### Diagrama de componentes

O diagrama de componentes apresenta a organização modular do sistema, incluindo interface de usuário, API Gateway, módulos de negócio, serviços de suporte e camada de persistência.

<img src="imagens/diagrama-de-componentes.png" alt="Diagrama de componentes do SGO" width="900"/>

**Arquivo PlantUML:** [`codigos/diagrama-de-componentes.puml`](codigos/diagrama-de-componentes.puml)

---

### Diagrama de implantação

O diagrama de implantação mostra dispositivos de acesso, CDN/load balancer, servidor de aplicação, API Gateway, módulos internos, PostgreSQL com réplica de leitura, Redis, S3, filas e notificações, além de monitoramento.

<img src="imagens/diagrama-de-implantacao.png" alt="Diagrama de implantação do SGO" width="900"/>

**Arquivo PlantUML:** [`codigos/diagrama-de-implantacao.puml`](codigos/diagrama-de-implantacao.puml)
