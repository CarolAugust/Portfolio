# Caroline Augusto · Portfólio de desenvolvimento Full Stack

[Ver portfólio](https://carolineau-portfolio.vercel.app/pt) · [LinkedIn](https://www.linkedin.com/in/carolineaugusto/)

Sou desenvolvedora Full Stack Júnior em Curitiba. Trabalhei com sistemas para logística, incluindo um CRM comercial e uma aplicação de gestão de pátio. Neste site, apresento meus projetos, as tecnologias que utilizo e minha trajetória de suporte a sistemas até o desenvolvimento web.

## Estrutura

O site usa Next.js 16, React 19 e next-intl. Os textos em português e inglês ficam em [messages/pt.json](messages/pt.json) e [messages/en.json](messages/en.json). Ao mudar uma chave de tradução, atualize os dois arquivos.

## Execução local

Com Node.js 22 e npm instalados, execute na raiz do repositório

```sh
npm install
npm run dev
```

Abra [localhost:3000/pt](http://localhost:3000/pt). Para conferir a tradução, acesse [/en](http://localhost:3000/en).

## Verificação

- `npm run lint` verifica o código com ESLint.
- `npm run build` gera a versão de produção.
- `npm start` serve a versão compilada.
