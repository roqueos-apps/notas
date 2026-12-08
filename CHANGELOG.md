# Changelog

O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/), e o projeto
usa [versionamento semântico](https://semver.org/lang/pt-BR/).

## [Não lançado]

## [0.1.5] - 2026-12-07

### Segurança

- dompurify 3.5.1, o mesmo do RoqueOS, fecha o CVE-2026-144292.

## [0.1.4] - 2026-11-28

### Mudado

- **As Notas moram na casca do kit (`@roqueos-apps/ui` 0.8.2)**, como os apps de dentro do
  RoqueOS: o menu da esquerda com Todas, Fixadas e as etiquetas (cada uma com a contagem), que
  abre com a largura arrastável, recolhe num trilho de ícones e esconde (Cmd ou Ctrl+B, pelo
  `sistema.atalhos`), e lembra o modo no armazenamento do app. No celular (o `sistema.tela`) é
  uma faixa só no topo, com a gaveta, a nova nota e os ajustes. A busca fica na barra; as
  etiquetas saem da fileira de chips e viram seções do menu. A seção Fixadas sem nenhuma nota
  diz isso, em vez do vazio de criar a primeira.
- O app declara as capacidades `tela` e `atalhos` (app-sdk 0.4.0).

## [0.1.3] - 2026-11-28

### Mudado

- O `app-sdk` sobe para a 0.4.0, que traz `sistema.tela` (celular ou mesa, ponteiro e área
  segura) e `sistema.atalhos` como capacidades opcionais.
- O kit `@roqueos-apps/ui` sobe para a 0.8.0: o texto e os botões do kit passam de 4,5:1 de
  contraste no tema claro e no escuro (0.7.0), e a casca de app fica disponível.
- O teste do painel de IA confere o `acoes: []` que o host falso registra desde o `app-sdk` 0.3.0.

### Adicionado

- A documentação no padrão da família: `docs/` em inglês (índice, começar, arquitetura,
  referência, operação, quando quebra, glossário, integrações, modelo de ameaças, testes e
  decisões) com o par em português em `docs/pt-BR/`, declarados em `docs/docs.json`. O
  `README.md` e o `CONTRIBUTING.md` passam a ser em inglês, com o par em `README.pt-BR.md` e
  `docs/pt-BR/CONTRIBUTING.md`.

## [0.1.2] - 2026-10-08

### Segurança

- `dompurify` 3.3.1 → 3.4.16, a mesma versão exata do RoqueOS. A 3.3.1 tem os advisories de
  mutation-XSS, `ADD_ATTR`/`ADD_TAGS` e `SAFE_FOR_TEMPLATES` corrigidos entre a 3.3.2 e a 3.4.16
  (`yarn audit` do RoqueOS em 08/10/2026). O `markdownSeguro` não muda de contrato.
- `vue` de desenvolvimento 3.5.29 → 3.5.43 (`@vue/server-renderer` < 3.5.42, XSS).

### Mudado

- O kit de interface (`@roqueos-apps/ui`) entra por HTTPS (`github:roqueos-apps/ui#v0.6.0`), no
  mesmo commit de antes (`d2a66cb`). Pelo `git+ssh` o GitHub Actions não instalava sem chave,
  nem com o repo aberto (medido em 29/09 no `verificar`: `Permission denied (publickey)`).

## [0.1.1] - 2026-09-28

A auditoria de paridade de 28/09/2026 (Goal 28): o founder pediu que nenhuma funcionalidade
se perdesse na saída do núcleo.

### Adicionado

- `paridade.json`: o inventário do que as Notas fazia dentro do RoqueOS, item por item, e o que
  aconteceu com cada coisa na saída (52 itens: 39 mantidas, 13 mudaram, 0 perdidas). Cada item
  cita o teste deste repo que o prova, ou a evidência, e o RoqueOS confere o arquivo no pacote
  instalado: teste citado que não existe mais, estado de dúvida ou perda sem decisão escrita
  reprovam. O arquivo vai no pacote (`files`).

### Corrigido

- **O resultado da IA que chega depois de trocar de nota não escreve mais na nota nova.** O
  agente pode terminar com o painel fechado (pelo botão, ou porque o post-it pediu outra nota);
  o texto da outra nota era trocado pelo resultado da primeira. O defeito já existia dentro do
  RoqueOS. Fechar o painel com a mesma nota aberta continua aplicando o resultado nela.
- **No app do iPhone, a lista e o rodapé do editor voltam a ficar acima da barra de gestos**:
  a margem de baixo volta a usar a `--safe-area-inset-bottom` que o RoqueOS congela, com o
  `env()` só de reserva, como as Notas faziam antes da saída.

### Mudado

- A folha dos ajustes fecha também arrastando a alça para baixo, como fechava dentro do
  RoqueOS (kit `ui` 0.6.0).

## [0.1.0] - 2026-09-27

As Notas saem do RoqueOS para o próprio repositório, falando com ele pelo `app-sdk` 0.2.0 e
desenhadas com o kit `ui` 0.1.0. Para quem usa, a nota, o post-it da mesa e as preferências
continuam os mesmos: mesmo lugar na conta, mesmos campos, mesma chave.

### Mudado

- Cada ação grava só o campo que mudou (título e texto, fixar, etiquetas, mostrar na mesa).
  Antes a nota inteira ia a cada tecla e, com ela aberta, desfazia o arraste do post-it na
  mesa.
- Nota nova abre o editor na hora, sem esperar o sistema confirmar: sem rede, criar não trava
  mais a tela.
- Com as Notas abertas, clicar em outro post-it da mesa troca a nota aberta. Antes o pedido
  chegava e era ignorado.
- O painel de IA é o do sistema, aberto dentro do editor.
- O editor é opaco de verdade: a lista não aparece mais fantasma por trás do texto.
- As dicas da barra de Markdown estão nos dez idiomas (eram em inglês em todos).
- Os avisos dizem o que aconteceu: "Nota excluída" (era a pergunta "Tem certeza que deseja
  excluir?") e "Nota salva em Documentos" (era o rótulo do botão). Convidado que tenta criar
  uma nota é avisado de que precisa entrar, em vez de nada acontecer.
- A descrição do app está traduzida nos dez idiomas (oito estavam em inglês).
- O Markdown usa uma instância própria do `marked`, sem mexer na configuração global que o
  RoqueOS usa em outros lugares.
