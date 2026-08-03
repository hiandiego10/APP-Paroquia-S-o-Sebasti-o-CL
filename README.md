# ⛪ Paróquia Digital - São Sebastião

> Aplicativo Web (PWA) focado em Inclusão Digital, Comunicação e Transparência Financeira para o Terceiro Setor.

## 📌 Sobre o Projeto

Este projeto foi desenvolvido como parte da disciplina de **Atividade Extensionista II** do curso de CST em Redes de Computadores. O objetivo principal é democratizar o acesso à informação da Paróquia São Sebastião (Conselheiro Lafaiete - MG), substituindo murais físicos por um aplicativo acessível e introduzindo um portal de transparência para os dízimos e doações.

A aplicação foi desenhada com foco em **Inclusão Digital**, possuindo uma interface limpa, fontes legíveis e navegação intuitiva, pensando especialmente no público de maior faixa etária.

## 🚀 Funcionalidades

- **🏠 Painel de Avisos:** Sincronização em tempo real de horários de missas e recados da comunidade.
- **📊 Portal de Transparência:** Prestação de contas mensal detalhada, exibindo entradas (dízimo) e saídas (contas, manutenção e obras sociais).
- **📖 Liturgia Diária:** Acesso direto às leituras do dia, integrando com o portal oficial da CNBB (Redução do uso de papel).
- **💙 Dízimo Digital:** Facilitação de doações via cópia de chave PIX.
- **📞 Contato Integrado:** Redirecionamento automático para a secretaria via WhatsApp.

## 🛠️ Tecnologias e Arquitetura

O projeto utiliza uma arquitetura **Serverless** de baixo custo e alta disponibilidade, dividida em:

**Front-End:**
- `HTML5` e `CSS3` (Efeitos de *Glassmorphism* e *Design* Responsivo)
- `JavaScript` Vanilla (ES6+, consumo de APIs via `fetch` assíncrono)
- Padrão **PWA (Progressive Web App)** para instalação nativa no celular direto pelo navegador.

**Back-End / Banco de Dados:**
- **Google Sheets:** Utilizado como banco de dados (SGBD) para fácil manuseio pela secretaria da paróquia.
- **Google Apps Script:** Criação de uma **API RESTful (JSON)** nativa para servir os dados da planilha. *Esta solução foi implementada para superar bloqueios clássicos de CORS e lentidão no consumo direto de arquivos CSV.*

**Hospedagem:**
- **Netlify:** *Deploy* contínuo e gestão de certificados SSL (HTTPS).

## ⚙️ Como Executar Localmente

Como a aplicação consome uma API externa em nuvem, rodá-la localmente é extremamente simples, não exigindo a instalação de dependências como Node.js ou bancos de dados locais.

