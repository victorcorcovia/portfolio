# Portfólio pessoal | Victor Corcovia

Site pessoal que apresenta minha formação, experiência, tecnologias e projetos de desenvolvimento de software.

**Acesse:** [corcovia.dev](https://corcovia.dev/)

## Tecnologias

- HTML5 e CSS3 para a estrutura e o layout responsivo.
- JavaScript para as interações e animações da interface.
- Font Awesome para os ícones.
- Firebase Hosting para a publicação do site.

## Executar localmente

Não é necessário instalar dependências JavaScript nem gerar um build.

1. Clone o repositório:

   ```bash
   git clone https://github.com/victorcorcovia/portfolio.git
   cd portfolio
   ```

2. Com Python 3 instalado, inicie um servidor HTTP local:

   ```bash
   python -m http.server 8000 --bind 127.0.0.1
   ```

   No Linux, use `python3` se `python` não estiver disponível.

3. Abra [http://127.0.0.1:8000](http://127.0.0.1:8000) no navegador. Para encerrar o servidor, pressione `Ctrl+C`.

## Estrutura

| Arquivo ou pasta | Responsabilidade |
| --- | --- |
| `index.html` | Conteúdo e seções do portfólio |
| `style.css` | Estilos, identidade visual e responsividade |
| `script.js` | Interações, mensagens e animações |
| `assets/` | Imagens e favicon |

## Verificação antes de contribuir

- Abra a página em uma janela desktop e em uma janela mobile.
- Verifique os links de navegação e de projetos.
- Teste a preferência de movimento reduzido do sistema operacional.
- Confirme que não há erros no console do navegador.
- Não inclua credenciais, dados privados ou arquivos locais de configuração no Git.

O código do site pode ser revisado sem alterar o ambiente publicado.
