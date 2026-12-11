# Homepage

Página inicial pessoal para o navegador: seus sites favoritos em **cards** (ou em **lista**), com imagem de cada página, saudação, temas claro e escuro e um cartão com seus dados de desenvolvedor.

É **um único arquivo HTML**. Não precisa de servidor, instalação, conta nem build: basta abrir `index.html` no navegador.

<!-- Coloque aqui uma captura de tela: ![Homepage](docs/screenshot.png) -->

---

## Funcionalidades

- **Cadastro rápido de páginas.** Informe o link e o nome, a descrição e a imagem são preenchidos automaticamente. Também dá para:
  - colar um link com `Ctrl+V` em qualquer lugar da página;
  - arrastar um link para a janela;
  - pressionar `N`.
- **Imagem de cada página.** É usada a imagem de descrição do site (`og:image`). Se o site não tiver uma, entra uma captura de tela (snapshot). Você também pode informar a URL de uma imagem sua.
- **Cards ou lista.** Os itens ocupam toda a largura da tela, sem barras laterais. O tamanho dos cards é ajustável, e a lista pode ser exibida sem imagens.
- **Reorganizar arrastando.** Arraste qualquer item para mudar a ordem. Os demais abrem espaço com animação.
- **Busca instantânea.** `/` vai para a busca e `Enter` abre o primeiro resultado.
- **Saudação personalizada.** "Bom dia / Boa tarde / Boa noite" com seu nome, mais hora, data e uma mensagem do dia (clique para trocar).
- **Temas.**
  - Modos Claro, Escuro e Automático. O automático segue o tema do sistema ou um **horário** que você define (ex.: dia das 06:00 às 18:00).
  - Temas de dia: Claro, Sépia e Menta. Temas de noite: Escuro, Meia-noite, Preto e Vinho.
- **Cartão de desenvolvedor.** Avatar e dados públicos do GitHub, link do perfil, endereços Git com botão de copiar e atalhos para repositórios, pull requests, issues e notificações.
- **Backup.** Exporte e importe tudo (páginas e preferências) em JSON.
- **Desfazer exclusão** e **abrir links em nova aba** (opcional).

---

## Instalação

### 1. Baixe o projeto

Com Git:

```bash
git clone https://github.com/felipehfj/homepage.git
```

Ou, sem Git: na página do repositório, clique em **Code → Download ZIP** e extraia a pasta.

Guarde a pasta em um local fixo, por exemplo `D:\homepage` ou `~/homepage`. Os navegadores apontam para esse caminho, então evite mover a pasta depois.

### 2. Descubra o endereço do arquivo

Abra o `index.html` no navegador (clique duplo, ou arraste para uma janela) e copie o endereço da barra. Ele tem este formato:

| Sistema | Exemplo de endereço |
|---|---|
| Windows | `file:///D:/homepage/index.html` |
| macOS | `file:///Users/seu-usuario/homepage/index.html` |
| Linux | `file:///home/seu-usuario/homepage/index.html` |

Esse é o endereço usado nos passos abaixo.

---

## Configurando no navegador

> Por segurança, a maioria dos navegadores **não permite** usar um arquivo local como página de **nova aba** sem uma extensão. A página pode ser usada como página **ao iniciar** e no **botão Página inicial**. Veja [Usar como nova aba](#usar-como-nova-aba) para as alternativas.

### Google Chrome

1. Abra `chrome://settings/onStartup`.
2. Marque **Abrir uma página específica ou um conjunto de páginas**.
3. Clique em **Adicionar uma nova página**, cole o endereço do arquivo e confirme.
4. Para ter um botão de início, abra `chrome://settings/appearance` e ative **Mostrar botão "Página inicial"**.
5. Escolha a opção de endereço personalizado e cole o mesmo endereço.

### Microsoft Edge

1. Abra `edge://settings/startHomeNTP`.
2. Em **Quando o Edge for iniciado**, escolha **Abrir estas páginas** → **Adicionar uma nova página** e cole o endereço.
3. Na mesma tela, ative **Mostrar botão Início na barra de ferramentas** e informe o mesmo endereço.

### Mozilla Firefox

1. Abra `about:preferences#home`.
2. Em **Página inicial e novas janelas**, escolha **URLs personalizadas…** e cole o endereço.
3. Para abrir a página ao iniciar o Firefox, vá em `about:preferences` e, em **Inicialização**, desmarque **Abrir janelas e abas anteriores**.

### Brave, Opera e Vivaldi

Esses navegadores são baseados no Chromium e seguem o mesmo caminho do Chrome:

- **Brave:** `brave://settings/getStarted` → *Ao iniciar* → abrir uma página específica.
- **Opera:** `opera://settings` → *Na inicialização* → abrir uma página específica.
- **Vivaldi:** `vivaldi://settings/startup` → *Página inicial* e *Página de inicialização*.

### Safari (macOS)

O Safari permite usar a página também em novas janelas e novas abas, sem extensão:

1. Abra **Safari → Ajustes → Geral**.
2. Em **Página inicial**, cole o endereço do arquivo.
3. Em **Novas janelas abrem com** e **Novas abas abrem com**, escolha **Página Inicial**.

### Usar como nova aba

Para Chrome, Edge, Firefox e similares, há duas alternativas:

1. **Extensão de nova aba personalizada.** Na loja de extensões do navegador, procure por *"custom new tab URL"* e informe o endereço do arquivo. Confira as permissões da extensão antes de instalar.
2. **Publicar no GitHub Pages.** No repositório, vá em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`. A página fica disponível em `https://<seu-usuario>.github.io/homepage/`, um endereço web comum que funciona com qualquer extensão de nova aba e em qualquer computador.

> Os dados ficam salvos **por navegador e por endereço**. A versão aberta como arquivo local e a versão do GitHub Pages têm cadastros separados. Use **Exportar/Importar backup** para levar suas páginas de uma para a outra.

---

## Como usar

### Adicionar uma página

1. Clique em **Adicionar** (ou pressione `N`).
2. Cole o link. Nome, descrição e imagem são buscados automaticamente.
3. Ajuste o que quiser:
   - **Imagem de descrição da página:** a imagem que o próprio site define para compartilhamento.
   - **Snapshot:** uma captura de tela do site. Na primeira vez pode aparecer uma imagem de "carregando"; recarregue a página depois de alguns segundos.
   - **URL de imagem:** qualquer imagem sua.
4. Clique em **Salvar**.

Atalhos para adicionar mais rápido: copie um link e pressione `Ctrl+V` na página, ou arraste um link da barra de endereço para a janela.

### Organizar

- **Mudar a ordem:** clique, segure e arraste um card.
- **Editar ou excluir:** passe o mouse sobre o card e use os botões no canto. Depois de excluir, é possível **Desfazer**.
- **Cards ou lista:** use os botões no topo. O controle deslizante ajusta o tamanho dos cards.

### Personalizar

- **Seu nome:** clique no nome ao lado da saudação, digite e pressione `Enter`.
- **Mensagem do dia:** clique na mensagem para ver outra.
- **Tema:** o botão de sol/lua no topo alterna entre Claro, Escuro e Automático. Para escolher os temas de dia e de noite e o horário de troca, use o menu **⋮ → Aparência**.
- **Dados de desenvolvedor:** clique no avatar ou no selo `@usuário` e depois em **Editar dados**. Lá você informa o usuário, o link do GitHub e os endereços Git (um por linha).

### Atalhos de teclado

| Tecla | Ação |
|---|---|
| `N` | Adicionar página |
| `/` | Ir para a busca |
| `Enter` (na busca) | Abrir o primeiro resultado |
| `Esc` | Limpar a busca, fechar janelas e painéis |
| `Ctrl+V` | Adicionar a página do link copiado |

### Backup

No menu **⋮**:

- **Exportar backup (JSON):** baixa um arquivo com todas as páginas e preferências.
- **Importar backup (JSON):** adiciona as páginas de um backup. Links já cadastrados são ignorados.

Faça backups de vez em quando: os dados ficam no armazenamento local do navegador (`localStorage`) e são apagados se você limpar os dados de navegação.

---

## Privacidade e serviços externos

Não há servidor próprio: tudo o que você cadastra fica no seu navegador. Para buscar informações, a página consulta alguns serviços públicos e gratuitos, que recebem apenas o endereço consultado:

| Serviço | Para quê |
|---|---|
| [Microlink](https://microlink.io) | Título, descrição e imagem das páginas cadastradas (limite gratuito de cerca de 50 consultas por dia) |
| [mShots (WordPress.com)](https://s.wordpress.com/mshots/v1/) | Capturas de tela das páginas |
| Google Favicons | Ícone de cada site |
| [GitHub API](https://docs.github.com/rest/users/users) | Avatar e dados públicos do perfil no cartão de desenvolvedor |

Se um serviço estiver fora do ar, a página continua funcionando. Nesse caso, os cards usam uma imagem de reserva ou a inicial do nome.

---

## Estrutura do projeto

```
homepage/
├── index.html   # a aplicação inteira (HTML, CSS e JavaScript)
└── README.md
```

Para personalizar mais a fundo, edite o `index.html`:

- **Mensagens de saudação:** constantes `MESSAGES` e `WEEKDAY_MSG`.
- **Cores dos temas:** blocos CSS `[data-theme="..."]`.
- **Nomes dos temas:** objeto `Theme` no `<head>`.
