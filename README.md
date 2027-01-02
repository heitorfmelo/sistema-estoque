<a href="https://heitorfmelo.github.io"><img src="./assets/banner.svg" alt="Nexora Estoque" width="100%"></a>

# Nexora Estoque · Estoque e compras para empresas

![Status](https://img.shields.io/badge/Dispon%C3%ADvel-22ff88?style=for-the-badge&labelColor=0a0720)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=for-the-badge&labelColor=0a0720)
![Next.js](https://img.shields.io/badge/Next.js_16-000000?logo=nextdotjs&logoColor=white&style=for-the-badge&labelColor=0a0720)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white&style=for-the-badge&labelColor=0a0720)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=for-the-badge&labelColor=0a0720)

> Repositório vitrine. O código-fonte é privado. Aqui estão as telas, o que o sistema faz e as decisões técnicas.

---

## Telas

<table>
<tr><td width="50%" valign="top"><img src="docs/telas/estoque_painel.jpg" alt="Painel: valor do estoque, itens a repor, lotes a vencer e consumo por setor" width="100%"><br><sub>Painel: valor do estoque, itens a repor, lotes a vencer e consumo por setor</sub></td><td width="50%" valign="top"><img src="docs/telas/estoque_produto.jpg" alt="Ficha do produto com régua de nível, gráfico do saldo, lotes e últimas compras" width="100%"><br><sub>Ficha do produto com régua de nível, gráfico do saldo, lotes e últimas compras</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/estoque_mov.jpg" alt="Nova movimentação com busca por nome, código ou leitor de código de barras" width="100%"><br><sub>Nova movimentação com busca por nome, código ou leitor de código de barras</sub></td><td width="50%" valign="top"><img src="docs/telas/estoque_sugestao.jpg" alt="Sugestão de compra que gera um pedido por fornecedor" width="100%"><br><sub>Sugestão de compra que gera um pedido por fornecedor</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/estoque_validade.jpg" alt="Lotes vencidos e a vencer, com baixa por perda" width="100%"><br><sub>Lotes vencidos e a vencer, com baixa por perda</sub></td><td width="50%" valign="top"><img src="docs/telas/estoque_abc.jpg" alt="Curva ABC e estoque mínimo sugerido pelo consumo real" width="100%"><br><sub>Curva ABC e estoque mínimo sugerido pelo consumo real</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/estoque_cotacao.jpg" alt="Cotação por link: cada fornecedor responde pelo celular e o menor preço já vem escolhido" width="100%"><br><sub>Cotação por link: cada fornecedor responde pelo celular e o menor preço já vem escolhido</sub></td><td width="50%" valign="top"><img src="docs/telas/estoque_celular.jpg" alt="No celular: o preço do fornecedor, a contagem pela câmera e a requisição do setor" width="100%"><br><sub>No celular: o preço do fornecedor, a contagem pela câmera e a requisição do setor</sub></td></tr>
<tr><td colspan="2" valign="top"><img src="docs/telas/estoque_diagnostico.jpg" alt="Diagnóstico: erros com código, testes do servidor e a última cópia de segurança" width="100%"><br><sub>Diagnóstico: erros com código, testes do servidor e a última cópia de segurança</sub></td></tr>
</table>

---

## Engenharia

* Saldo nunca editado à mão: o estoque é a soma das movimentações, e cada uma guarda tipo, quem fez, quando e o setor de destino. Correções entram como ajuste.
* Operações com vários itens gravam tudo ou nada (kits, recebimento de compra, inventário), sem deixar o estoque pela metade.
* Importação de NF-e pelo XML com o fornecedor identificado pelo CNPJ e os itens ligados pelo código do fornecedor; a mesma nota nunca entra duas vezes.
* Reposição pelo consumo real: sugestão de compra pelo consumo recente e pelo prazo de reposição, curva ABC e estoque mínimo sugerido.
* Planilhas exportadas sem risco: um texto começando com "=" vira texto, nunca fórmula no Excel.

## Segurança

* Perfis de acesso, proteção CSRF, senhas criptografadas e login que trava após senhas erradas, por conta e pela conexão real.
* Conta desativada perde o acesso na hora, e trocar a senha derruba os acessos abertos em outros aparelhos.
* Aviso por e-mail ao administrador: login bloqueado, administrador entrando de uma rede nova e senha alterada.
* Só o domínio oficial responde, sistema fora do Google e licença acompanhada pela [Nexora Licenças](https://github.com/heitorfmelo/nexora-licencas).
* Páginas de Privacidade, Termos de uso e Acessibilidade, com a empresa cliente como dona dos dados.

## Stack

`TypeScript` • `Node.js` • `NestJS` • `Prisma` • `PostgreSQL` • `Next.js 16` • `React 19` • `Tailwind CSS` • `shadcn/ui` • `Chart.js` • `Code 128` • `Ed25519` • `Docker Compose` • `Vitest` • `Playwright` • `axe-core` • `GitHub Actions`

---

## O que o sistema faz

| Módulo | Na prática |
|---|---|
| Painel do estoque | Valor em estoque pelo custo médio, itens abaixo do mínimo, lotes a vencer, consumo dos últimos 30 dias e quantos dias o estoque dura no ritmo atual |
| Produtos | Código, código de barras, local na prateleira, unidade (UN, KG, L, M…), mínimo, máximo, prazo de reposição e fornecedores |
| Movimentações | Dez tipos de entrada e saída (compra, produção, devolução, consumo por setor, venda, perda, ajuste, transferência), com quantidades decimais |
| Lotes e validade | Saldo por lote; as saídas usam primeiro o que vence antes e o sistema avisa o que está perto de vencer |
| Números de série | Para notebooks, ferramentas e equipamentos: cada série tem histórico de entrada e saída |
| Kits | A saída de um kit baixa todos os componentes de uma vez, ou nada se faltar algum |
| Compras | Pedido do rascunho ao recebimento, inteiro ou parcial; o custo médio se atualiza sozinho |
| Importação de NF-e | Envia o XML, confere os itens e confirma: fornecedor e produtos novos são cadastrados e a mesma nota nunca entra duas vezes |
| Sugestão de compra | Calcula quanto comprar pelo consumo recente e pelo prazo de reposição e monta um pedido por fornecedor |
| Inventário | Folha de contagem por categoria ou corredor; a diferença vira ajuste numa única operação |
| Relatórios | Posição do estoque, consumo por departamento e centro de custo, validades, curva ABC e mínimo sugerido |
| Etiquetas e avisos | Etiqueta com código de barras (Code 128) para a prateleira e alertas de estoque baixo e validade |
| Requisição de material | O setor pede, o gestor aprova ou recusa com o motivo e o almoxarifado entrega tudo ou em partes, com o nome de quem levou |
| Cotação por link | O fornecedor preenche o preço no celular, sem criar conta; o sistema compara, marca o menor e cria os pedidos |
| Câmera do celular | Lê o código de barras na saída e na contagem, uma etiqueta atrás da outra |
| Resumo da semana | E-mail de segunda-feira com o que acabou, o que está no mínimo, o que vai vencer e quanto saiu |
| Diagnóstico | Cada erro ganha um código e o administrador vê o que falhou, em qual tela e quantas vezes; testa o servidor na hora e copia tudo para o suporte |

Para quem: almoxarifados de empresas, indústrias, hospitais, escolas, construtoras e comércios.
Banco PostgreSQL, licença acompanhada pela [Nexora Licenças](https://github.com/heitorfmelo/nexora-licencas).

---

## O comercial

<table>
<tr>
<td width="34%" valign="top"><a href="https://www.instagram.com/_nexorateam/"><img src="docs/telas/comercial.jpg" alt="Capa do comercial do Nexora Estoque" width="100%"></a></td>
<td valign="middle">

O café acabou e ninguém avisou, e a planilha ainda diz que tem doze. O comercial começa no galpão escuro e, quando a luz acende, o sistema aparece em uso: a baixa pelo celular, o aviso de estoque mínimo, a cotação por link e a nota fiscal que entra pelo arquivo.

Fiz o vídeo do roteiro ao som: cenário, luz e câmera em 3D no Blender, e a tela é a do sistema funcionando, com dados fictícios.

[Assistir no Instagram @_nexorateam](https://www.instagram.com/_nexorateam/)

</td>
</tr>
</table>

## Qualidade

1.601 testes automatizados, no servidor e no navegador (computador e celular), rodados em 31/12/2026. Cada tela é aberta com cada perfil (sem login, operador, gestor, auditor e administrador) para conferir quem entra e quem é barrado, inclusive nos envios.

Antes de cada versão eu ataco o próprio sistema: nas 355 tentativas feitas contra os seis sistemas web da Nexora, todas foram barradas. Nenhuma biblioteca com falha conhecida (`npm audit`) e nenhuma violação de acessibilidade (`axe-core`).

### Novidades (dezembro de 2026)

- Requisição de material com aprovação, cotação por link com vários fornecedores e contagem contínua pela câmera do celular.
- Ações em lote nas listas, busca em tudo com `Ctrl+K` e entrada em duas etapas para quem quiser ligar.
- Reescrito em TypeScript, com Next.js 16, React 19, NestJS, Prisma e PostgreSQL. O visual e todas as funções foram mantidos e conferidos tela a tela.
- Tela de Diagnóstico, só para o administrador: cada erro com um código, testes do servidor na hora, telas lentas e a última cópia de segurança. Não guarda nome, IP nem o que a pessoa digitou, e some em 90 dias.
- Teste de estresse com 300 mil movimentações e 6 mil produtos, com 600 pessoas usando ao mesmo tempo, sem nenhum erro.
- Exportar 300 mil movimentações para planilha caiu de 56 s para 9 s.
- Banco desligado no meio do uso: o sistema avisa, volta sozinho em menos de um segundo e o saldo continua certo.
- Cópia de segurança diária com restauração testada, e tudo sobe com `docker compose up`.
- Excluir usuário agora é excluir de verdade: quem não tem histórico é apagado; quem tem some das listas, perde o acesso e aparece como "(excluído)" no que já registrou.

---

<div align="center">

### Quer o Nexora Estoque na sua empresa?

Implantação com a cara da sua empresa e suporte direto comigo.

<a href="https://wa.me/5579998500905?text=Ol%C3%A1%2C%20Heitor!%20Vim%20pelo%20GitHub%20(vitrine%20do%20Nexora%20Estoque)%20e%20quero%20saber%20mais%20sobre%20o%20Nexora%20Estoque."><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/whatsapp.svg" alt="Falar no WhatsApp" height="56"></a>
<a href="https://heitorfmelo.github.io"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/portfolio.svg" alt="Portfólio 3D" height="56"></a>
<a href="https://github.com/heitorfmelo"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/github.svg" alt="Todos os produtos" height="56"></a>

[Chamar no WhatsApp](https://wa.me/5579998500905?text=Ol%C3%A1%2C%20Heitor!%20Vim%20pelo%20GitHub%20(vitrine%20do%20Nexora%20Estoque)%20e%20quero%20saber%20mais%20sobre%20o%20Nexora%20Estoque.) · [Abrir o portfólio 3D](https://heitorfmelo.github.io) · [Ver todos os produtos](https://github.com/heitorfmelo)

<sub>© Nexora Team · Heitor Freitas Melo · Todos os direitos reservados. Repositório vitrine: o código-fonte não é público.</sub>

</div>
