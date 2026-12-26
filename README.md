# Agendamento da limpeza de fossa — Montividiu-GO

![Google Apps Script: JavaScript V8](imagens/selos/apps-script.svg)
![Google Planilhas: banco de dados](imagens/selos/planilhas.svg)
![Aplicativo instalável pelo link](imagens/selos/aplicativo.svg)
![Testes: 417 verificações passando](imagens/selos/testes.svg)
![Situação: uso a partir de 2027](imagens/selos/situacao.svg)
![Código privado](imagens/selos/codigo.svg)

Sistema que organiza o serviço público de limpeza de fossa da Secretaria de Obras de Montividiu, em Goiás. O cidadão pede pelo celular ou no balcão e recebe na hora o protocolo e a data. O responsável pelo caminhão registra cada atendimento no celular, com foto.

> [!IMPORTANT]
> Esta página é só a **apresentação** de um projeto, para portfólio. **Não é um canal oficial de atendimento** e não recebe pedidos. O código é privado. Os nomes, telefones, endereços, protocolos e fotos das imagens são **inventados**.

## Telas

### O cidadão pede a limpeza

<table>
<tr><th align="center">1. Preenche o pedido</th><th align="center">2. Confere os dados</th><th align="center">3. Recebe o protocolo e a data</th></tr>
<tr>
<td align="center" valign="top"><img src="imagens/pedido-cidadao.png" width="250" alt="Formulário do pedido no celular, com nome, telefone, endereço e autorizações"></td>
<td align="center" valign="top"><img src="imagens/conferencia.png" width="250" alt="Tela de conferência dos dados, com os botões Confirmar pedido e Corrigir"></td>
<td align="center" valign="top"><img src="imagens/pedido-pronto.png" width="250" alt="Tela de pedido registrado, com o protocolo 1007 e a data da limpeza"></td>
</tr>
</table>

### O responsável faz a rota

<table>
<tr><th align="center">1. Vê um pedido por vez</th><th align="center">2. Tira a foto do serviço</th><th align="center">3. A foto sai com a legenda</th></tr>
<tr>
<td align="center" valign="top"><img src="imagens/rota-responsavel.png" width="250" alt="Rota do dia no celular, com endereço, botões Mapa e Ligar, Concluído e Não atendido"></td>
<td align="center" valign="top"><img src="imagens/rota-foto.png" width="250" alt="Tela de limpeza concluída, com a foto e o botão de enviar"></td>
<td align="center" valign="top"><img src="imagens/foto-legenda.jpg" width="250" alt="Foto com legenda: protocolo, requerente, endereço, data, hora e responsável"></td>
</tr>
</table>

### A equipe acompanha a lista do dia

<img src="imagens/lista-do-dia.png" width="820" alt="Lista do dia, com o pedido atrasado primeiro e os demais em ordem de bairro, rua, quadra e lote">

As telas do celular são do próprio sistema, rodando em modo de teste. No lugar da foto do serviço há um desenho. A lista do dia fica numa planilha: a imagem é uma reprodução, com os dados e a ordem calculados pelo programa.

## O problema

- Um servidor passava o dia anotando pedidos numa planilha.
- A data de cada limpeza era definida à mão, com prazo de até 5 dias úteis.
- A lista era impressa e entregue ao responsável pelo caminhão, sem registro de que o serviço foi feito.
- Um ponto facultativo de última hora obrigava a ligar para cada cidadão para remarcar.

## A solução

| Necessidade | Como o sistema resolve |
| --- | --- |
| Receber pedidos | Página no celular para o cidadão e formulário no balcão para a equipe |
| Definir a data | Escolhe o primeiro dia útil com vaga e respeita feriados e o limite de limpezas por dia |
| Evitar pedido repetido | Reconhece o mesmo imóvel mesmo escrito de jeitos diferentes, como “Qd. 12” e “Quadra 12” |
| Mudar a data por decreto | Remarca só os pedidos do dia bloqueado e prepara o aviso ao cidadão |
| Organizar o dia | Atrasados primeiro, depois bairro, rua, quadra e lote |
| Comprovar o serviço | Foto obrigatória, com protocolo, endereço, data e hora na legenda |
| Cuidar dos dados pessoais | O cidadão concorda com o uso dos dados só para a limpeza, e a página não mostra dados de outras pessoas |

## Arquitetura

```mermaid
flowchart LR
    C[Cidadão] --> P[Página de pedido<br/>no celular]
    E[Equipe] --> F[Formulário<br/>do balcão]
    R[Responsável<br/>pelo caminhão] --> T[Rota do dia<br/>no celular]
    P --> S[Programa<br/>Google Apps Script]
    F --> S
    T --> S
    S <--> G[(Google Planilhas<br/>pedidos e calendário)]
    S --> D[(Google Drive<br/>fotos)]
    S -.->|ainda não ativado| W[Aviso por WhatsApp]
```

O sistema usa ferramentas do Google e não precisa de servidor próprio nem de mensalidade. O envio de avisos por WhatsApp, quando for ativado, é cobrado por mensagem.

## Tecnologias

- **Programa:** Google Apps Script (JavaScript V8)
- **Dados e fotos:** Google Planilhas e Google Drive
- **Telas:** HTML, CSS e JavaScript puro, sem bibliotecas
- **Aplicativo:** site estático instalável pelo link, sem loja de aplicativos
- **Avisos:** integração programada com a API oficial do WhatsApp, da Meta
- **Testes:** Node.js e GitHub Actions

## Testes

São **417 verificações automáticas**, todas passando em 26/12/2026. Há também uma busca por caracteres invisíveis no código. Os testes imitam a planilha, o Drive, o relógio e o envio de mensagens. Por isso, rodam sem tocar em dados de verdade.

Elas cobrem o agendamento, os pedidos repetidos, os feriados, a remarcação, as falhas de envio, a página do cidadão, a rota com foto e o aplicativo. Rodam sozinhas a cada envio de código.

## Situação

**Já funciona, testado no celular:**

- pedido, consulta e cancelamento pelo cidadão;
- rota do responsável, com mapa, ligação e foto;
- aplicativo instalado no celular.

**Falta:**

- começar o uso com a população, previsto para 2027;
- criar a conta na Meta e aprovar o modelo da mensagem, para ativar os avisos por WhatsApp;
- orientar a equipe e instalar o aplicativo no celular do responsável.

O atendimento por chatbot ficou como ideia para o futuro.

---

Desenvolvido por José, servidor municipal de Montividiu-GO, com o Claude Code. Todos os direitos reservados.
