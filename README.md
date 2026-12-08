# Meu Corre — controle de ganhos para entregadores e motoristas de app

Mini aplicativo web (PWA) para lançar ganhos do iFood, 99 Food e corridas de moto, controlar combustível e KM rodado, e acompanhar o **repasse semanal do iFood**. Funciona offline, sem servidor e sem banco de dados: tudo fica salvo no próprio aparelho (`localStorage`).

## O que tem

- **Resumo**: lucro líquido, faturamento bruto, combustível, taxa da moto, KM rodado, bruto por KM, líquido por KM e média por dia, com filtros **Hoje / Semana / Mês / Total**, mais ganhos por plataforma e aviso de turno em andamento.
- **Lançar**: um lançamento por turno/dia, com **um único KM inicial e KM final** (vale para o dia todo, não importa a plataforma), os **ganhos separados por plataforma** (iFood, 99 Food e Moto), o **abastecimento** e a **taxa da corrida de moto** (taxa para rodar com comissão zero).
  - Rodando iFood e 99 juntos: lance só o KM inicial e o KM final e divida os ganhos pelos campos de cada plataforma.
  - Comece o turno só com o **KM inicial** e salve. No fim do dia, toque em **Encerrar turno** (tela Resumo) para lançar KM final e ganhos.
- **Repasse iFood** (aba só para isso): previsão de repasse. O ciclo fecha de **segunda a domingo** e o pagamento cai na **quarta-feira da semana seguinte**. Cada semana mostra o valor, a data exata do pagamento e o botão **Marcar como recebido**.
- **Total do dia**: aparece ao vivo no formulário (ganhos das 3 plataformas − combustível − taxa da moto, somando lançamentos do mesmo dia) e no cabeçalho de cada dia no Histórico.
- **Histórico**: lançamentos agrupados por dia, com **Editar** e **Excluir**, mais **Exportar / Importar backup (.json)**.

## Arquivos

```
index.html            o app inteiro (HTML + Tailwind via CDN + JavaScript)
manifest.json         dados de instalação do PWA
sw.js                 service worker (cache/offline)
icon-192.png          ícone
icon-512.png          ícone
apple-touch-icon.png  ícone do iPhone
README.md             este arquivo
```

Os arquivos ficam todos **na mesma pasta** (sem subpastas).

## Como publicar no GitHub Pages (grátis)

1. Crie uma conta em https://github.com (se ainda não tiver).
2. Clique em **New repository**, dê um nome (ex.: `meu-corre`), deixe **Public** e clique em **Create repository**.
3. Na página do repositório, clique em **uploading an existing file** (ou **Add file → Upload files**), selecione **todos os arquivos** desta pasta e clique em **Commit changes**.
4. Vá em **Settings → Pages**. Em **Build and deployment → Source**, escolha **Deploy from a branch**, branch **main**, pasta **/ (root)**, e clique em **Save**.
5. Espere 1 a 2 minutos. O endereço será algo como `https://SEU-USUARIO.github.io/meu-corre/`.

> Alternativa: na Vercel ou Netlify, importe o repositório (ou arraste a pasta) e publique sem nenhuma configuração.

> O app precisa abrir por **https** (como no GitHub Pages). Abrir o `index.html` direto do celular/arquivo não ativa a instalação nem o modo offline.

## Como instalar na tela inicial

**iPhone (Safari):**
1. Abra o endereço do app no **Safari**.
2. Toque em **Compartilhar** (quadrado com seta pra cima).
3. Role e toque em **Adicionar à Tela de Início** → **Adicionar**.

**Android (Chrome):**
1. Abra o endereço do app no Chrome.
2. Toque em **Instalar app** (botão no topo do app) ou, no menu ⋮, em **Instalar aplicativo / Adicionar à tela inicial**.

## Importante: seus dados

- Os dados ficam **somente neste aparelho**. Não há nuvem nem sincronização entre celulares.
- No iPhone, o app instalado na tela inicial guarda os dados **separados do Safari**. **Instale primeiro e só depois comece a lançar.** Se já lançou no Safari, use **Exportar backup** lá e **Importar backup** no app instalado.
- Faça **Exportar backup** de vez em quando (Histórico → Backup dos dados) e antes de trocar de celular ou limpar dados do navegador.
- Importar um backup **substitui** os dados atuais do aparelho.

## Observações sobre os cálculos

- **KM rodado** = soma de (KM final − KM inicial) dos turnos encerrados. Turnos sem KM final não entram.
- **Bruto por KM** = faturamento bruto do período ÷ KM rodado. **Líquido por KM** = lucro líquido ÷ KM rodado. Ambos usam todo o faturamento do período; para o número ser fiel, lance o KM de todos os turnos.
- **Lucro líquido** = faturamento bruto (soma das 3 plataformas) − combustível − taxa da corrida de moto.
- Semana vai de **segunda a domingo**, sempre no fuso horário do aparelho.
- O KM é do turno inteiro, então rodar iFood e 99 ao mesmo tempo não duplica quilometragem. Se fizer mais de um turno no mesmo dia, faça um lançamento para cada (cada um com seu KM inicial/final).
- O **repasse do iFood** considera só o campo iFood; 99 Food e Moto não entram nele.
- Backups da versão anterior (uma plataforma por lançamento) são convertidos automaticamente ao importar.

## Testar no computador

```bash
python3 -m http.server 8080
# abra http://localhost:8080
```

## Atualizar o app

Troque os arquivos no repositório. Se o app já estiver instalado, ele pega a versão nova na próxima vez que abrir com internet. Se mudar os arquivos em cache, aumente o número em `VERSION` dentro do `sw.js` (ex.: `meu-corre-v4`).

## Sobre o Tailwind via CDN

O Tailwind é carregado de `https://cdn.tailwindcss.com` (prático para projetos pequenos). O service worker guarda uma cópia para o app abrir offline depois da primeira visita. A **primeira abertura precisa de internet**.
