<a href="https://heitorfmelo.github.io"><img src="./assets/banner.svg" alt="Nexora Estoque" width="100%"></a>

# 📦 Nexora Estoque · Gestão Inteligente de Estoque e Compras

![Status](https://img.shields.io/badge/Status-Em_Produ%C3%A7%C3%A3o-success?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.11+-blue?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Framework-Flask_3.0-black?style=for-the-badge&logo=flask&logoColor=white)
![Database](https://img.shields.io/badge/Database-Relational_ORM-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

> **Aviso:** Este é um repositório vitrine. O código-fonte desta aplicação é mantido em repositório privado por questões de propriedade intelectual. Este documento descreve a arquitetura, a modelagem de dados e as decisões de engenharia aplicadas no desenvolvimento do ERP.

---

## 📸 Telas

<table>
<tr><td width="50%" valign="top"><img src="docs/telas/estoque_painel.jpg" alt="Painel: valor do estoque, itens a repor, lotes a vencer e consumo por setor" width="100%"><br><sub>Painel: valor do estoque, itens a repor, lotes a vencer e consumo por setor</sub></td><td width="50%" valign="top"><img src="docs/telas/estoque_produto.jpg" alt="Ficha do produto com régua de nível, gráfico do saldo, lotes e últimas compras" width="100%"><br><sub>Ficha do produto com régua de nível, gráfico do saldo, lotes e últimas compras</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/estoque_mov.jpg" alt="Nova movimentação com busca por nome, código ou leitor de código de barras" width="100%"><br><sub>Nova movimentação com busca por nome, código ou leitor de código de barras</sub></td><td width="50%" valign="top"><img src="docs/telas/estoque_sugestao.jpg" alt="Sugestão de compra que gera um pedido por fornecedor" width="100%"><br><sub>Sugestão de compra que gera um pedido por fornecedor</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/estoque_validade.jpg" alt="Lotes vencidos e a vencer, com baixa por perda" width="100%"><br><sub>Lotes vencidos e a vencer, com baixa por perda</sub></td><td width="50%" valign="top"><img src="docs/telas/estoque_abc.jpg" alt="Curva ABC e estoque mínimo sugerido pelo consumo real" width="100%"><br><sub>Curva ABC e estoque mínimo sugerido pelo consumo real</sub></td></tr>
</table>

---

## 🧠 Engenharia

* **Saldo nunca editado à mão:** o estoque é a soma das movimentações, e cada uma guarda tipo, quem fez, quando e o setor de destino. Correções entram como ajuste.
* **Operações com vários itens gravam tudo ou nada** (kits, recebimento de compra, inventário), sem deixar o estoque pela metade.
* **Importação de NF-e pelo XML** com o fornecedor identificado pelo CNPJ e os itens ligados pelo código do fornecedor; a mesma nota nunca entra duas vezes.
* **Reposição pelo consumo real:** sugestão de compra pelo consumo recente e pelo prazo de reposição, curva ABC e estoque mínimo sugerido.
* **Planilhas exportadas sem risco:** um texto começando com "=" vira texto, nunca fórmula no Excel.

## 🔐 Segurança

* Perfis de acesso, proteção CSRF, senhas criptografadas e login que trava após senhas erradas, por conta e pela conexão real.
* Conta desativada perde o acesso na hora, e trocar a senha derruba os acessos abertos em outros aparelhos.
* Aviso por e-mail ao administrador: login bloqueado, administrador entrando de uma rede nova e senha alterada.
* Só o domínio oficial responde, sistema fora do Google e licença acompanhada pela **[Nexora Licenças](https://github.com/heitorfmelo/nexora-licencas)**.
* Páginas de Privacidade, Termos de uso e Acessibilidade, com a empresa cliente como dona dos dados.

## 🛠️ Stack

`Python` • `Flask` • `Flask-SQLAlchemy` • `Flask-Migrate (Alembic)` • `Flask-Login` • `Flask-WTF` • `MySQL` (ou SQLite para testar) • `xmltodict` • `python-barcode` • `cryptography (Ed25519)` • `Flask-Compress` • `Chart.js` • `Gunicorn` (Linux) • `Waitress` (Windows) • `Pytest`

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

## ✅ Qualidade

**270 testes automatizados**, revisados em dezembro de 2026. Cada tela é aberta com cada perfil (sem login, operador, gestor, auditor e administrador) para conferir quem entra e quem é barrado, inclusive nos envios, e os fluxos completos são testados do começo ao fim.

### 🆕 Novidades (dezembro de 2026)

- Excluir usuário agora é excluir de verdade: quem não tem histórico é apagado; quem tem some das listas, perde o acesso e aparece como "(excluído)" no que já registrou.
- Teste de carga com volume de empresa grande (150 mil movimentações) e 100 e depois 1.000 pessoas usando ao mesmo tempo, sem nenhum erro.
- Telas mais rápidas com volume grande: movimentações de 0,5 s para 0,03 s, validade de 1,1 s para 0,1 s e avisos de 0,7 s para 0,1 s.
- Alerta de tela lenta: se alguma tela demorar, o responsável é avisado antes de o cliente reclamar.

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
