# CLAUDE.md — MINA

Fonte de verdade para o Claude neste repositório.
Ler integralmente antes de qualquer ação.

---

## O que é

App desktop offline para curador judicial registrar e controlar
as finanças de um curatelado (prestação de contas judicial).
Instalação única, single-curatelado, sem login no MVP.

---

## Domínio

### Curatelado e curadores
O curatelado é a pessoa sob curatela judicial — incapaz de gerir
seus próprios bens. Os curadores são responsáveis legais que
administram suas finanças e prestam contas periodicamente ao juiz.

### Períodos
Cada período corresponde a um mês/ano de competência. É a unidade
central da prestação de contas: tem saldo inicial, status
(aberto/conciliado) e concentra todos os lançamentos daquele mês.
Não é um extrato bancário — é um instrumento jurídico com começo,
meio e fim. O saldo inicial de cada período é herdado do saldo
final do anterior.

### Lançamentos diretos
Movimentações que transitam pela conta-gestão do curatelado
(receitas e despesas bancárias). Têm saldo acumulado calculado
linha a linha a partir do saldo inicial do período.

### Lançamentos indiretos
Compras e pagamentos realizados pelos curadores em nome do
curatelado que **não** transitam pela conta-gestão. Controlados
separadamente por curador, com cota e carry-over.

### Aportes
Recursos adicionais que os curadores contribuem mensalmente para
garantir a subsistência do curatelado. O valor da cota é fixo por
curador, definido externamente ao app e informado manualmente.
Pode ser cumprido via:
- **Depósito direto** — entra na conta-gestão (lançamento direto,
  categoria "Aporte Curador")
- **Lançamentos indiretos** — compras pagas pelo curador,
  registradas na aba Indiretos

O carry-over é a diferença entre o compromisso (cota) e o
realizado (direto + indireto) no período. Calculado em memória.

---

## Stack

- **Frontend:** Vue 3 + Vite + Vue Router + Pinia + AG Grid + Lucide
- **Backend nativo:** Tauri 2 (Rust) — `src-tauri/src/lib.rs`
- **Banco:** SQLite via `tauri-plugin-sql` (migrations em `src-tauri/schema*.sql`)
- **PDF:** `lopdf` (mesclagem) + `sha2` (hash de arquivo)
- **Drag & drop:** `vue-draggable-plus`
- Projeto em: `~/Projetos/mina`
- Comando dev: `pnpm tauri dev`

---

## Schema (v7 — migrations incrementais)

- `configuracao` — pasta raiz de comprovantes, avatares, tema
- `pessoa` — tipo: `curador | curatelado | contribuinte`; soft delete
- `conta` — vinculada a pessoa; `ativa DEFAULT 0`; unique (pessoa, agencia, numero)
- `categoria` — `tipo`: entrada/saida/neutro; `disponivel_em`: direto/indireto/ambos
  - Fixas do sistema (v3): `Aporte Período`, `Aporte Realizado`
- `periodo` — `status`: aberto/conciliado; `saldo_inicial`; unique (mes, ano)
- `lancamento` — `tipo`: direto/indireto; `conta_id NOT NULL`; `ordem`
  - Indiretos: `pessoa_id` obrigatório; `ordem = 0` = linha de cota do sistema
- `comprovante` — `status`: inbox/disponivel; `hash_arquivo UNIQUE`; `caminho_arquivo`
  - `nome_curto`, `numero_documento`, `seq_documento` (v6)
  - `mesclado_em`, `mesclado_em_id` (v7)
- `comprovante_categoria` — N:M entre comprovante e categoria

---

## Comandos Rust (`invoke_handler`)

- `iniciar_watcher(path)` — monitora pasta; emite evento `comprovante:novo`
- `escanear_pasta(path)` — lista PDFs/imagens na pasta
- `mesclar_pdfs(caminhos, destino)` → `{ destino, hash }`
- `calcular_hash(caminho)` → SHA-256 do arquivo
- `excluir_arquivo(caminho)` → remove fisicamente

---

## Views implementadas

- `LancamentosDiretosView` — CRUD, drag & drop de ordem, busca, saldo acumulado
- `LancamentosIndiretosView` — abas por curador; linhas fixas Cota + Depósito direto; carry-over
- `ComprovantesView` — datagrid inbox/disponível, side panel de identificação e classificação, mesclagem de PDFs, exibição inline via `convertFileSrc`
- `CategoriaView`, `ContaView`, `PessoaView`, `ConfiguracoesView`, `AtivarContaView`, `Inicio`

---

## Componentes

- Modais: `ModalNovoPeriodo`, `ModalNovoLancamento`, `ModalLancamento`, `ModalConciliar`, `ModalEditarCota`
- UI: `AppMenu`, `AppModal`, `AppSelect`, `AppToggle`, `AppToolbar`, `AppInputData`
- Misc: `FloatLabel`, `FloatSelect`, `NativeSelect`, `InputCpf`, `InputData`

---

## Convenções críticas

- Proposta completa antes de qualquer implementação
- Uma mudança por vez; sem decisões silenciosas de design/UX
- Nada considerado pronto sem teste manual no Tauri
- Soft delete via `deletado_em` — nunca DELETE em pessoa, conta, lancamento, comprovante
- `conta_id` obrigatório em todo lançamento
- Categorias do sistema referenciadas pelo nome (`Aporte Período`, `Aporte Realizado`)
- Arquivos de comprovante servidos via `convertFileSrc` (nunca `file://`)

---

## Pendências conhecidas

1. **Comprovantes — count zerado** — coluna comprovantes mostra sempre `0` nos Diretos e Indiretos
2. **Vinculação comprovante ↔ lançamento** — `lancamento.comprovante_id` existe no schema mas não está conectado na UI
3. **Watcher** — evento `comprovante:novo` emitido; handler no Vue não verificado
4. **Relatórios** — não implementados na versão Tauri
5. **Dashboard** — não implementado na versão Tauri
6. **Empacotamento** — distribuição Tauri a definir

---

## Ambiente dev

- OS: Fedora 45 Workstation (Wayland)
- Editor: VSCode
- Gerenciador JS: pnpm
- Rust: via rustup
