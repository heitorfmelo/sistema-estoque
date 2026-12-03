<a href="https://heitorfmelo.github.io"><img src="./assets/banner.svg" alt="Nexora Estoque" width="100%"></a>

# 📦 Nexora Estoque · Gestão Inteligente de Estoque e Compras

![Status](https://img.shields.io/badge/Status-Em_Produ%C3%A7%C3%A3o-success?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.11+-blue?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Framework-Flask_3.0-black?style=for-the-badge&logo=flask&logoColor=white)
![Database](https://img.shields.io/badge/Database-Relational_ORM-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

> **Aviso:** Este é um repositório vitrine. O código-fonte desta aplicação é mantido em repositório privado por questões de propriedade intelectual. Este documento descreve a arquitetura, a modelagem de dados e as decisões de engenharia aplicadas no desenvolvimento do ERP.

---

## 🎯 Visão Geral da Arquitetura

O **Nexora Estoque** é uma aplicação monolítica modular projetada para resolver a complexidade da gestão de cadeia de suprimentos, desde a automação de entrada (Parsing de XML/NFe) até o consumo interno por centro de custo e inteligência de reposição. 

A arquitetura foi construída utilizando o **Application Factory Pattern** e **Blueprints** do Flask, garantindo a separação estrita de domínios (Produtos, Movimentações, Inteligência, NFe, Compras, etc.), o que permite escalabilidade horizontal e facilidade na manutenção do código.

---

## 🧠 Engenharia e Lógica de Negócios (Core Features)

### 1. Motor de Inteligência de Reposição (Curva ABC & Lead Time)
O sistema não depende de palpites humanos para reposição. Ele implementa um motor de análise preditiva:
*   **Média Móvel Ponderada:** O sistema analisa o histórico de movimentações de saída dos últimos 90 dias, aplicando pesos maiores aos meses mais recentes (Peso 3, Peso 2 e Peso 1) para identificar a tendência real de consumo.
*   **Estoque Mínimo Dinâmico:** O cálculo do ponto de pedido cruza a média de consumo diário com o *Lead Time* (tempo de entrega do fornecedor cadastrado no produto) adicionando uma margem de segurança (Safety Factor).
*   **Classificação ABC Automática:** Os itens são reclassificados dinamicamente nas categorias A, B ou C com base no volume financeiro de consumo (Consumo Mensal × Preço de Custo) simulando o Princípio de Pareto (80/20).

### 2. Automação Ingestion de NFe (XML)
Redução a zero do *Data Entry* manual para novos suprimentos:
*   Processamento assíncrono de arquivos `.xml` utilizando `xmltodict`.
*   **Upsert Inteligente:** O algoritmo verifica a existência de fornecedores pelo CNPJ e de produtos pelo SKU/EAN. Caso não existam, realiza o cadastro automático.
*   **PO (Purchase Order) Automática:** A importação gera um Pedido de Compra (`purchase_orders`) no banco, atrela os itens com seus respectivos custos (`purchase_order_items`) e já efetua o lançamento no *Ledger* de estoque de forma transacional, atualizando o Custo Médio do item instantaneamente.

### 3. Modelagem de Inventário Complexo
O controle de estoque vai além da contagem de inteiros, suportando tipologias avançadas:
*   **Rastreabilidade de Seriais (Unique Tracking):** Itens de alto valor ativam a *flag* `is_serial_tracked`. O sistema exige o vínculo de uma string única (serial) na entrada e na saída (`serial_items`), permitindo saber exatamente quando uma unidade específica entrou, por qual NF, e para onde foi destinada.
*   **Estrutura de Kits (BOM - Bill of Materials):** Produtos marcados como `is_kit` possuem uma lista de materiais (`product_kit_components`). O sistema impede a entrada/saída direta de um kit; em vez disso, uma transação SQL calcula e dá baixa recursiva/proporcional em todos os componentes atrelados para garantir o princípio ACID.

### 4. Ledger Imutável e Auditoria (Centros de Custo)
*   **Event Sourcing (Ledger):** O saldo de estoque (`current_stock`) não é apenas um número editável, ele é o reflexo de um histórico imutável na tabela `stock_movements`.
*   **Rastreabilidade de ponta a ponta:** Toda movimentação exige um `movement_type` (Ex: `IN_PURCHASE`, `OUT_USE`, `OUT_LOSS`), é timestamped, e obrigatoriamente vinculada ao `user_id` (Operador) e ao `department_id` (Centro de Custo/Departamento solicitante).

---

## 🗄️ Modelagem de Dados (Schema Overview)

O banco de dados relacional foi estritamente normalizado (3NF) usando SQLAlchemy. As principais entidades incluem:

*   **`products` & `categories`:** Suporta categorização hierárquica (Self-referential parent_id).
*   **`stock_movements` (O Coração do Sistema):** Chaves estrangeiras para `products`, `users` (auditoria), `purchase_order_items` (origem financeira) e `departments` (destino).
*   **`purchase_orders` & `purchase_order_items`:** Gestão de status de compras (`PENDING`, `COMPLETED`, `CANCELED`) ligados ao Fornecedor (`suppliers`).
*   **`notifications`:** Sistema de mensageria em banco de dados (`is_read`, `reference_id`) alimentado por *CRON jobs* internos para alertar sobre lotes próximos ao vencimento e rupturas de estoque.

---

## 🧩 O que o sistema faz

| Módulo | Na prática |
|---|---|
| 📊 **Painel do estoque** | Valor em estoque pelo custo médio, itens abaixo do mínimo, lotes a vencer, consumo dos últimos 30 dias e quantos dias o estoque dura no ritmo atual |
| 🏷️ **Produtos** | Código, código de barras, local na prateleira, unidade (UN, KG, L, M…), mínimo, máximo, prazo de reposição e fornecedores |
| 🔄 **Movimentações** | Dez tipos de entrada e saída (compra, produção, devolução, consumo por setor, venda, perda, ajuste, transferência), com quantidades decimais |
| ⏳ **Lotes e validade** | Saldo por lote; as saídas usam primeiro o que vence antes e o sistema avisa o que está perto de vencer |
| 🔢 **Números de série** | Para notebooks, ferramentas e equipamentos: cada série tem histórico de entrada e saída |
| 🧰 **Kits** | A saída de um kit baixa todos os componentes de uma vez, ou nada se faltar algum |
| 🛒 **Compras** | Pedido do rascunho ao recebimento, inteiro ou parcial; o custo médio se atualiza sozinho |
| 🧾 **Importação de NF-e** | Envia o XML, confere os itens e confirma: fornecedor e produtos novos são cadastrados e a mesma nota nunca entra duas vezes |
| 💡 **Sugestão de compra** | Calcula quanto comprar pelo consumo recente e pelo prazo de reposição e monta um pedido por fornecedor |
| 📋 **Inventário** | Folha de contagem por categoria ou corredor; a diferença vira ajuste numa única operação |
| 📈 **Relatórios** | Posição do estoque, consumo por departamento e centro de custo, validades, curva ABC e mínimo sugerido |
| 🏷️ **Etiquetas e avisos** | Etiqueta com código de barras (Code 128) para a prateleira e alertas de estoque baixo e validade |

**Para quem:** almoxarifados de empresas, indústrias, hospitais, escolas, construtoras e comércios.
Banco **MySQL** (ou SQLite para testar), licença acompanhada pela **[Nexora Licenças](https://github.com/heitorfmelo/nexora-licencas)**.

---

## 🛡️ Stack Tecnológica & Infraestrutura

*   **Linguagem & Web Framework:** Python 3.11, Flask 3.0.0
*   **Database & ORM:** SQLite (desenvolvimento) migrável para PostgreSQL via `DATABASE_URL`, SQLAlchemy 3.1.1, Flask-Migrate (Alembic)
*   **Autenticação:** Flask-Login com criptografia de hash (Werkzeug Security), implementando Role-Based Access Control (RBAC) com níveis: Admin, Gestor e Funcionário.
*   **Frontend:** Server-side rendering com Jinja2, CSS3 Vanilla otimizado (Dark Mode natively suportado via LocalStorage), e Chart.js para Analytics.
*   **Infraestrutura Alvo:** Deploy projetado para VPS Linux nativo rodando Gunicorn/Nginx.

---
*Para dúvidas técnicas sobre a implementação da inteligência de reposição, as transações em banco de dados para os itens serializados, ou o design de rotas do Flask, eu estou disponível para discussões aprofundadas.*

---

<div align="center">

### 💬 Quer o Nexora Estoque na sua empresa?

Implantação com a cara da sua empresa e suporte direto comigo.

<a href="https://wa.me/5579998500905?text=Ol%C3%A1%20Heitor%21%20Vi%20o%20Nexora%20Estoque%20no%20GitHub%20e%20quero%20saber%20mais."><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/whatsapp.svg" alt="Falar no WhatsApp" height="56"></a>
<a href="https://heitorfmelo.github.io"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/portfolio.svg" alt="Portfólio 3D" height="56"></a>
<a href="https://github.com/heitorfmelo"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/github.svg" alt="Todos os produtos" height="56"></a>

**[💬 Chamar no WhatsApp](https://wa.me/5579998500905?text=Ol%C3%A1%20Heitor%21%20Vi%20o%20Nexora%20Estoque%20no%20GitHub%20e%20quero%20saber%20mais.) · [🌐 Abrir o portfólio 3D](https://heitorfmelo.github.io) · [🧊 Ver todos os produtos](https://github.com/heitorfmelo)**

<sub>© Nexora Team · Heitor Freitas Melo · Todos os direitos reservados. Repositório vitrine: o código-fonte não é público.</sub>

</div>
