# Projeto: Baphalmoniácos

O Baphalmoniácos é uma aplicação web de um cardápio de comida coreana. O cliente pode criar uma conta, entrar no sistema, consultar os pratos e escolher uma foto de perfil. O administrador, por sua vez, cadastra e edita as categorias e os pratos por meio de um painel próprio.

**Equipe:** Júlia Rayane Gomes Silva e Maria Isabely Gomes da Silva

## Tecnologias

O servidor foi feito com Node.js (versão 22.8 ou superior), Express e TypeScript. Os dados ficam em um banco SQLite, acessado pelo Prisma. O login usa token JWT, as senhas são guardadas com bcrypt, a validação dos dados é feita com Zod, o envio de fotos usa Multer e o envio de e-mails usa Nodemailer. O front-end é escrito em HTML e JavaScript. Para os testes, usamos o `node:test`, o Supertest, o Vitest com JSDOM e o Playwright.

## Organização das pastas

Tudo fica dentro da pasta `projeto-backend`:

- `src/`: código do servidor. O arquivo `app.ts` monta e exporta o Express sem abrir a porta, e o `index.ts` apenas chama o `listen`. Essa separação permite testar as rotas sem iniciar o servidor.
- `public/`: páginas HTML, imagens e os módulos JavaScript do front-end (`public/js`).
- `prisma/`: esquema do banco e seed.
- `tests/unit/`: testes de unidade.
- `tests/api/`: testes das rotas da API.
- `tests/front/`: testes dos módulos do front-end.
- `tests/e2e/`: testes de ponta a ponta no navegador.
- `tests/helpers/` e `tests/setup/`: funções de apoio e o script que recria o banco de teste.

## Como instalar

Dentro da pasta `projeto-backend`, execute:

```bash
npm install
cp .env.example .env
npx prisma generate
npm run e2e:install
```

Depois de copiar o `.env.example` para `.env`, troque o valor de `JWT_SECRET` por um texto longo e aleatório. O último comando baixa o Chromium que o Playwright usa e só precisa ser feito uma vez.

Para executar a aplicação:

```bash
npm run db:load
npm run dev
```

O sistema fica disponível em `http://localhost:3000`.

## Variáveis de ambiente

O arquivo `.env` guarda os dados reais do servidor e não vai para o Git. O `.env.example` serve de modelo para criá-lo. Os arquivos `.env.test` e `.env.e2e` são usados apenas pelos testes e podem ir para o Git, pois não têm nenhum segredo. Cada um usa um banco próprio (`test.db` e `e2e.db`), que é apagado e criado de novo a cada execução.

Nesses dois arquivos, o servidor de e-mail aponta para um endereço que não existe (`127.0.0.1:1`). Isso foi feito de propósito, para garantir que nenhum e-mail real seja enviado durante os testes.

## Scripts

| Script | O que faz |
|---|---|
| `npm run dev` | Inicia o servidor em modo de desenvolvimento |
| `npm run build` e `npm start` | Compilam o projeto e executam a versão compilada |
| `npm run db:migrate` | Cria e aplica as migrações do banco |
| `npm run db:load` | Aplica as migrações e executa o seed |
| `npm run test:unit` | Executa os testes de unidade |
| `npm run test:api` | Recria o banco de teste e executa os testes das rotas |
| `npm test` | Executa os testes de unidade e os das rotas |
| `npm run front:test` | Executa os testes do front-end |
| `npm run front:coverage` | Executa os testes do front-end e mostra a cobertura |
| `npm run coverage:server` | Executa os testes do servidor e mostra a cobertura |
| `npm run coverage` | Mostra a cobertura do servidor e a do front-end |
| `npm run e2e` | Recria o banco, inicia o servidor e executa o teste de ponta a ponta |
| `npm run test:all` | Executa a cobertura completa e o teste de ponta a ponta |

## O que cada tipo de teste garante

**Testes de unidade.** Verificam funções e middlewares de forma isolada, sem servidor, banco ou rede. Entre eles estão o schema de cadastro, a validação dos dados, a exigência do formato JSON, a verificação do token de login, o tratador de erros e as configurações de upload e de e-mail. Em cada caso, testamos o caminho válido, as entradas inválidas e os casos de borda, como valor ausente, texto vazio e caracteres fora do padrão ASCII.

**Testes das rotas.** Verificam se a API responde corretamente sem abrir uma porta, pois o `app` é chamado diretamente pelo Supertest. Eles percorrem criação, consulta, atualização e remoção de produtos e categorias, além de cadastro, login e envio de foto, conferindo as respostas 400, 401, 403, 404 e 409. Também garantem as regras de autorização: o cliente não acessa as rotas do administrador, e cada usuário enxerga somente os próprios dados. Os dados criados usam um sufixo aleatório e são apagados no final, de modo que a suíte pode ser repetida sem erro de duplicidade. O envio de e-mail é substituído por um mock.

**Testes do front-end.** Verificam os módulos de `public/js` sem navegador. O `fetch` e o `localStorage` são trocados por mocks, e os testes conferem a URL, o método, o cabeçalho `Authorization` e o tratamento das respostas de sucesso e de erro. Isso inclui o erro 401, que desloga o usuário, a resposta que não está em JSON e a falha de rede.

**Teste de ponta a ponta.** Verifica os fluxos completos no navegador, com o Playwright. No fluxo do cliente, ele se cadastra, entra, envia a foto de perfil e confere se ela aparece na tela, inclusive depois de recarregar a página e de sair da conta. No fluxo do administrador, ele cria uma categoria e um prato pelo painel e confere se o prato aparece no cardápio. Os elementos são localizados de forma acessível (`getByRole` e `getByLabel`) e os dados mudam a cada execução. O próprio Playwright inicia o servidor, conforme o `webServer` do arquivo `playwright.config.ts`.

## Testes rápidos e testes completos

Os testes rápidos são o `npm test` e o `npm run front:test`. Eles levam poucos segundos e devem ser executados a cada alteração no código, para descobrir logo se algo deixou de funcionar.

Os testes completos são o `npm run coverage` e o `npm run e2e`, ou o `npm run test:all`, que executa os dois. Eles demoram mais, pois medem a cobertura e abrem um navegador de verdade. Por isso, devem ser executados antes de entregar o trabalho ou de enviar mudanças importantes.

## Cobertura mínima

Se a cobertura ficar abaixo do mínimo definido, o comando termina com erro. Os valores são:

- **Servidor** (pasta `src`, sem o `index.ts` e os tipos): 80% das linhas, 75% das funções e 65% dos ramos (branches).
- **Front-end** (pasta `public/js`): 85% das linhas, das funções e dos comandos (statements), e 75% dos ramos.

Os relatórios mostram, arquivo por arquivo, as linhas que não foram cobertas, na coluna `Uncovered Line #s`. O relatório do front-end também é gerado em HTML, em `coverage/front/index.html`.
