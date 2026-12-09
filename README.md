# Consulta de Deadline por Booking — App GT Minas Motorista

> **Origem:** sugestão de um motorista, recebida por Edson Rafael dos Santos (Indicadores) em 09/12/2026.
> **Status:** proposta aprovada para desenvolvimento.
> **Plataformas:** App GT Minas Motorista (tela nova) + Site interno (ajuste na importação da planilha do Gerenciamento de Encomenda).

---

## 1. Problema

Hoje os analistas sobem a planilha de programação no site e as informações aparecem no **Gerenciamento de Encomenda** (número do container, lacre etc.).
O motorista, porém, **não tem como ver o deadline** da carga pelo app. Quando precisa saber até quando o container tem que entrar no terminal, ele liga ou manda mensagem para o operacional — gera retrabalho e risco de perder o deadline.

## 2. Solução proposta

Uma tela nova no app, **"Consulta Deadline"**, em que o motorista digita o **número da reserva / booking** e vê na hora:

| Campo exibido | Origem |
|---|---|
| Número do booking / reserva | planilha do Gerenciamento de Encomenda |
| Número do container | planilha (já existe) |
| Número do lacre | planilha (já existe) |
| Cliente | planilha |
| **Data e hora do deadline** | **planilha — coluna nova "Deadline"** |
| Situação do prazo (calculada) | app: *No prazo / Vence hoje / Vencido* |

Se o booking tiver mais de um container, a tela mostra **um cartão por container**.

## 3. Onde fica no app

- **Card novo na tela inicial**: "Consulta Deadline" (ícone de relógio/calendário), no mesmo padrão dos cards pretos atuais (Troca de Pneu, Meu Veículo, Documentos do Veículo…).
- **Menu lateral**: item "Consulta Deadline" no grupo **Geral** (ou Operação, se houver).
- Visual idêntico ao app atual: barra superior preta, botão principal amarelo, chips de filtro e cartões brancos com selo de status (mesmo estilo da tela *Documentação de Veículos*).

Protótipo navegável: [`prototipo/index.html`](prototipo/index.html) — abrir no navegador (pode usar o modo celular do Chrome).

## 4. Fluxo do motorista

1. Toca no card **Consulta Deadline**.
2. Digita o número do booking/reserva (aceita maiúsculas/minúsculas, ignora espaços e traços).
3. Toca em **Consultar**.
4. O app mostra os cartões com container, lacre, cliente e deadline, com selo de status:
   - 🟢 **No prazo** — faltam mais de 24 h
   - 🟠 **Vence hoje / em menos de 24 h** — mostra "faltam X h"
   - 🔴 **Vencido** — mostra "venceu há X h/dias"
5. As últimas 5 consultas ficam salvas no aparelho ("Consultas recentes") para tocar e consultar de novo.
6. Se não encontrar: mensagem *"Booking não encontrado. Confira o número ou fale com o operacional."* + botão **Suporte**.

## 5. Ajuste no site (importação da planilha)

| Item | O que fazer |
|---|---|
| Coluna **Booking/Reserva** | Confirmar se a planilha já traz. Se não, incluir. Campo-chave da busca. |
| Coluna **Deadline** | **Nova.** Data + hora (dd/mm/aaaa hh:mm). Se vier só a data, assumir 23:59 e mostrar "(sem horário)". |
| Coluna **Cliente** | Confirmar se já existe; se não, incluir. |
| Validação na importação | Aceitar deadline vazio (mostra "Deadline não informado" no app); rejeitar data inválida com aviso ao analista indicando a linha. |
| Tela Gerenciamento de Encomenda | Exibir também a coluna Deadline na grade do site. |
| Normalização | Gravar o booking normalizado (`MAIÚSCULO`, sem espaço/traço/ponto) num campo de busca `bookingBusca`. |

## 6. Modelo de dados sugerido (Firestore)

Aproveitar a coleção que já recebe a planilha do Gerenciamento de Encomenda, apenas acrescentando campos:

```text
encomendas/{id}
  booking:        "MSCU1234567"     // como veio na planilha
  bookingBusca:   "MSCU1234567"     // normalizado, indexado
  container:      "MSCU 123456-7"
  lacre:          "ML-0098123"
  cliente:        "Cliente X"
  deadline:       Timestamp          // NOVO
  deadlineSemHora: boolean           // NOVO (true se veio só a data)
  importadoEm:    Timestamp
  importadoPor:   "uid do analista"
```

Consulta do app: `where("bookingBusca", "==", valorDigitadoNormalizado)` — índice simples.

**Log de consulta** (para indicador de uso):

```text
consultasDeadline/{auto}
  uidMotorista, booking, encontrado (bool), dataHora
```

## 7. Regras de negócio e segurança

- O motorista só **consulta** — nenhuma edição pelo app.
- Busca por **booking exato** (não lista todos os bookings), para o motorista só ver o que ele já conhece.
- Exibir apenas: booking, container, lacre, cliente, deadline. **Não** exibir valores de frete, notas ou dados internos.
- Regras do Firestore: leitura dos campos acima liberada para usuário autenticado com perfil *motorista*; escrita só para perfis do site (analistas/admin).
- Status calculado no app com o horário do aparelho sincronizado com o servidor (usar `serverTimestamp` como referência quando possível).
- Funciona com internet fraca: mostrar carregando e, se falhar, "Sem conexão — tente de novo".

## 8. Melhorias futuras (fase 2 — não entram agora)

- Notificação push automática ao motorista vinculado: **24 h** e **6 h** antes do deadline.
- Ler o QR/código de barras do booking pela câmera.
- Mostrar terminal/porto de entrega e janela de agendamento.
- Indicador no site: deadlines perdidos por cliente/operação.

## 9. Critérios de aceite

- [ ] Planilha com coluna Deadline importa sem erro e o deadline aparece no Gerenciamento de Encomenda do site.
- [ ] No app, digitar um booking existente mostra container, lacre, cliente e deadline corretos.
- [ ] Booking com 2+ containers mostra um cartão para cada.
- [ ] Selos *No prazo / Vence hoje / Vencido* corretos conforme a hora atual.
- [ ] Booking inexistente mostra a mensagem de não encontrado.
- [ ] Busca ignora espaços, traços e maiúsculas/minúsculas.
- [ ] Motorista não consegue ver lista geral nem editar dados.
- [ ] Consultas ficam registradas em `consultasDeadline`.

## 10. Estimativa e responsáveis

| Etapa | Responsável | Estimativa |
|---|---|---|
| Incluir colunas na planilha modelo e alinhar com analistas | Edson + Operacional | 1 dia |
| Ajuste da importação no site + coluna na grade | Programadores | 1–2 dias |
| Tela Consulta Deadline no app | Programadores | 2–3 dias |
| Testes com 2–3 motoristas | Edson | 1 dia |

**Prioridade:** Alta — evita perda de deadline (multa/armazenagem/reprogramação) e reduz ligações ao operacional.

---
Contato: Edson Rafael dos Santos — Indicadores — indicadores@gtminas.com.br
