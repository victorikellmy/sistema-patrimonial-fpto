# Sistema de Gestão Patrimonial e Frota — FPTO

> **Repositório vitrine.** O código-fonte é privado e pertence à Fundação Pró-Tocantins. Aqui ficam a visão geral, a arquitetura e as decisões técnicas do sistema. As imagens usam somente dados fictícios.

Plataforma web interna em **produção** na Fundação Pró-Tocantins. Ela concentra o controle de cerca de 2 mil bens patrimoniais (importados das planilhas antigas), a gestão da frota e o requerimento de diárias num só lugar, com controle de acesso por perfil e trilha de auditoria.

**Meu papel:** desenvolvedor responsável por todo o ciclo: levantamento de requisitos, modelagem do banco, back-end, front-end, app Android, deploy e manutenção.

---

## ✨ Funcionalidades

| Módulo | O que faz |
|---|---|
| **Patrimônio** | Cadastro de bens, tombos, lotações (unidade + sala) e responsáveis; movimentações; depreciação e vida útil por categoria; anexos |
| **Levantamento patrimonial** | Checklist de conferência em campo, guia passo a passo e conclusão com bloqueio de alterações |
| **Pendências de patrimoniamento** | Fila de bens recebidos que ainda aguardam tombamento |
| **Frota** | Veículos, abastecimentos e deslocamentos lançados pelo próprio motorista, cautelas, apólices de seguro, sinistros e alertas de vencimento |
| **Diárias** | Requerimento com apuração automática pela tabela de valores da portaria vigente e cadastro de profissionais |
| **Relatórios** | Exportação em PDF e Excel e dashboard com indicadores |
| **Importação** | Carga inicial a partir de planilhas (Apache POI) |
| **Auditoria** | Registro de quem fez o quê e quando, com consulta pela administração |
| **Integração** | API autenticada que recebe os registros de recebimento do sistema de almoxarifado |
| **App Android** | Uso em campo pelos motoristas e fiscais (APK assinado e distribuído pelo próprio sistema) |

### 📱 App Android (Kotlin + Jetpack Compose)

- **Levantamento patrimonial em campo:** campanhas, guia por unidade e local com progresso, checklist (OK, avaria, não localizado) e foto pela câmera, comprimida antes do envio
- **Localizar bem** pelo tombo ou pela leitura do código de barras ou QR da plaqueta
- **Modo offline:** sem rede, as conferências ficam numa fila no aparelho (com foto) e são enviadas sozinhas quando a conexão volta
- Frota e diárias espelhando o portal: nota fiscal por foto, cautelas com termo em PDF e ações por perfil
- A navegação muda conforme o perfil (motorista, gerente, presidente, financeiro, admin)
- Credenciais em `EncryptedSharedPreferences` e HTTPS obrigatório fora do ambiente de desenvolvimento
- Retrofit/OkHttp, kotlinx.serialization e MVVM com ViewModels

---

## 🏗️ Arquitetura

```mermaid
flowchart LR
    U[Navegador<br/>React 19 + TS] -->|HTTPS / JSON| API
    A[App Android] -->|HTTPS / JSON| API
    ALM[Sistema de almoxarifado] -->|API autenticada| API
    subgraph Servidor de aplicação - Docker
      API[Spring Boot 3<br/>Java 21]
      DB[(PostgreSQL<br/>migrações Flyway)]
      API --> DB
    end
    API -.->|LDAP - em homologação| AD[Active Directory]
    API -->|NFS| ST[(Servidor de arquivos<br/>anexos)]
```

- **Back-end** em camadas (controller → service → repository) com DTOs e tratamento centralizado de exceções
- **Banco** versionado com migrações Flyway (15 em produção), incluindo índices de busca textual no PostgreSQL
- **Front-end** SPA com React Router e TanStack Query, mais um design system próprio documentado (tokens de cor, tipografia e componentes, tema claro e escuro)
- **Deploy** com Docker Compose, serviço systemd de inicialização automática e armazenamento de anexos via NFS em servidor separado
- **Fluxo Git** com branch de homologação, pull requests e commits no padrão Conventional Commits

---

## 🔐 Segurança e LGPD

- Autenticação com Spring Security; **login integrado ao Active Directory** (LDAP) em homologação
- Perfis de acesso (por exemplo: presidente com leitura da frota, gerente com permissão extra de abastecimento, motorista que só edita os próprios lançamentos)
- Senha provisória com **troca obrigatória** no primeiro acesso
- **Trilha de auditoria** das ações sensíveis
- Segredos apenas em variáveis de ambiente, nunca no código; senha do administrador gerada aleatoriamente no primeiro boot quando não configurada
- Correções aplicadas a partir de uma auditoria de segurança interna, com testes de regressão
- Página pública de política de privacidade

---

## 🧪 Qualidade

- 50 testes automatizados (JUnit 5, Spring Boot Test, Spring Security Test), incluindo testes específicos de validação dos itens de segurança
- Lint do front-end com oxlint

---

## 🛠️ Stack

`Java 21` `Spring Boot 3.3` `Spring Security` `Spring Data JPA` `Flyway` `PostgreSQL` `Apache POI` `OpenPDF` `React 19` `TypeScript` `Vite` `TanStack Query` `Chart.js` `Docker` `Linux` `LDAP / Active Directory` `Android`

---

## 📸 Telas

<!-- Adicione prints com DADOS FICTÍCIOS em docs/img/ e descomente:
![Dashboard](docs/img/dashboard.png)
![Frota](docs/img/frota.png)
![Levantamento](docs/img/levantamento.png)
-->
*Em breve: capturas com dados fictícios.*

---

Quer ver o sistema funcionando? Faço uma demonstração ao vivo mediante solicitação. Contato no [meu perfil](https://github.com/victorikellmy).
