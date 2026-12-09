# PetFinder

Front-end do projeto PetFinder desenvolvido com Angular 21, TypeScript, HTML e CSS.

## Requisitos
- Node.js 20.19+ ou 22.12+
- npm

## Como executar
1. Abra a pasta `petfinder` no VS Code.
2. No terminal, execute `npm install`.
3. Execute `npm start`.
4. Acesse `http://localhost:4200`.

## Integração com a API
O serviço de animais está configurado em `src/app/services/animal.ts` para utilizar `http://localhost:3000/api/animals`.
A API deve estar em execução para listar, consultar e cadastrar animais.

## Telas
- Início: apresentação do PetFinder e orientação de uso.
- Encontrar: listagem de animais, pesquisa e filtros por espécie e situação.
- Cadastrar: formulário de divulgação de animal.
- Detalhes: informações do anúncio e contato.
