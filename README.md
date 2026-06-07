# 🌱 Sistema Automatizado de Saúde & Nutrição Preventiva Corporativa

Este projeto consiste em uma solução integrada de **Engenharia de Dados**, **Automação de Processos (BPA)** e **Inteligência Artificial Generativa**. Desenvolvido com foco no ecossistema corporativo, o sistema otimiza a entrega de programas de bem-estar e saúde preventiva para colaboradores em escala, alinhando eficiência operacional à tecnologia *AI-First*.

---

## 🎯 Para que serve?

Em grandes corporações, os programas de qualidade de vida e endomarketing costumam esbarrar em dois problemas: **falta de personalização** (dicas genéricas que ninguém lê) ou **alto custo operacional** (nutricionistas e profissionais de RH precisando analisar caso a caso manualmente).

Esta automação resolve essa dor:
1. **Coleta de Dados Estruturada:** Captura os objetivos de saúde e restrições de forma simples.
2. **Análise Cognitiva Individualizada:** Utiliza um Modelo de Linguagem (LLM) para atuar como um assistente de nutrição virtual instantâneo.
3. **Engenharia de Dados Coorporativa:** Centraliza e armazena os dados históricos, criando uma base rica para análises analíticas futuras do RH.
4. **Comunicação Automatizada:** Garante que o usuário receba seu plano personalizado de forma ativa e sem fricção diretamente no e-mail.

---

## 🛠️ Arquitetura do Fluxo & Tecnologias

O pipeline de dados foi desenhado utilizando o **n8n** como orquestrador principal, conectando diferentes camadas tecnológicas:

* **Camada de Ingestão (Gatilho):** `n8n Form Trigger` - Interface web amigável para coleta dos dados dos colaboradores.
* **Camada de Processamento e IA:** `LLM Model / Gemini API (via Google Cloud / AI Studio)` - Responsável por interpretar o contexto textual do usuário (metas, rotinas e restrições alimentares) e gerar os micro-hábitos e snacks recomendados de forma personalizada.
* **Camada de Persistência (Armazenamento):** `Google Sheets API` - Atua como o repositório estruturado do sistema. Consolida as informações coletadas e os outputs gerados pela IA, simulando a estrutura inicial de um *Data Lake* corporativo para posterior análise de engajamento.
* **Camada de Entrega (Mensageria):** `Gmail API` - Dispara de forma assíncrona o plano customizado em formato legível para o e-mail do colaborador.

---

## 🚀 Onde esta solução poderia ser utilizada?

A flexibilidade deste pipeline permite que ele seja facilmente adaptado ou implementado em diferentes frentes de negócio:

### 1. Recursos Humanos (RH) & Endomarketing
Como parte do pacote de benefícios e onboarding de novos colaboradores, promovendo a cultura de saúde corporativa e bem-estar no home office ou escritório.

### 2. Clínicas de Saúde, Nutrição ou EdTechs
Sistemas de triagem inicial ou *intake* de pacientes. Antes da primeira consulta com o profissional humano, o paciente responde ao formulário e o sistema gera orientações iniciais de adaptação, otimizando o tempo do atendimento clínico.

### 3. Aplicativos de Wellness e Academias corporativas
Integração com plataformas de benefícios de bem-estar (como TotalPass ou Gympass) para engajar colaboradores que buscam metas específicas de performance física ou mental no ambiente de trabalho.

---

## 📐 Visão de Dados e Boas Práticas de Segurança

* **Estruturação de Dados:** O fluxo transforma dados não estruturados gerados pela IA em registros organizados por colunas relacionais, prontos para consumo por ferramentas de Business Intelligence (BI) como Microsoft Power BI.
* **Segurança e Conformidade (LGPD/Privacy-by-Design):** O projeto foi exportado seguindo padrões rígidos de segurança. Nenhuma credencial de acesso, chave privada de API (API Keys) ou token de autenticação (OAuth2) é exposto no código fonte do repositório, garantindo a integridade da infraestrutura.

---

## 📦 Como Importar e Executar este Projeto

1. Instale e execute o **n8n** (via npm ou Docker).
2. No painel do n8n, crie um novo fluxo e selecione a opção **"Import from File"**.
3. Escolha o arquivo `workflow-nutricao-ia.json` disponível neste repositório.
4. Configure as credenciais dos nós de destino:
   * Crie sua credencial de acesso para o modelo de IA.
   * Conecte sua conta Google Workspace para habilitar os nós do Google Sheets e Gmail.
5. Ative o fluxo (`Publish`) e utilize a URL de produção gerada no nó do formulário para testar.
