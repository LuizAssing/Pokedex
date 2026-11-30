# Pokédex

Projeto da Entrega Final do PM4. É uma Pokédex feita com HTML, CSS e JavaScript puro, sem frameworks. Os dados vêm direto da [PokéAPI](https://pokeapi.co).

## O que dá para fazer

- **Lista:** ver todos os Pokémon, carregando de 20 em 20.
- **Busca:** por nome ou número (`pikachu`, `25`, `#25`, `nº 0025`), na Pokédex inteira e não só no que já foi carregado.
- **Filtros:** por tipo e por geração (1ª a 9ª, de Kanto a Paldea), que podem ser usados juntos.
- **Detalhes de cada Pokémon:**
  - descrição oficial dos jogos, categoria, geração, habitat, taxa de captura, gênero e experiência base;
  - status base com o total, usando 255 (o maior valor que existe) como referência das barras;
  - fraquezas, resistências e imunidades, calculadas a partir dos tipos;
  - linha evolutiva com a condição de cada evolução (nível, pedra, troca…);
  - botões para ir ao Pokémon anterior e ao próximo.
- **Favoritos:** salvos no `localStorage` do navegador e sincronizados com a conta do usuário.
- **Conta:** cadastro e login de treinador (Supabase).

## Como rodar

1. Clone o repositório:
   ```
   git clone https://github.com/LuizAssing/Pokedex.git
   ```
2. Abra o arquivo `pokedex.html` no navegador. Também dá para usar a extensão Live Server do VS Code.

É preciso estar conectado à internet, porque os dados vêm da PokéAPI e o login usa o Supabase.

## Tecnologias

- HTML semântico (`header`, `nav`, `main`, `section`, `article`, `figure`, `dl`, `footer`)
- CSS com layout responsivo (grid, flexbox e `@media` para tablet e celular)
- JavaScript puro: `fetch`, manipulação do DOM e `localStorage`
- [PokéAPI](https://pokeapi.co): endpoints `/pokemon`, `/pokemon-species`, `/type`, `/generation` e `/evolution-chain`
- [Supabase](https://supabase.com): autenticação e tabela `favoritos`

## Estrutura

```
pokedex.html   telas: login, lista, detalhes e favoritos
style.css      estilos e responsividade
script.js      consumo da API, filtros, favoritos e login
```

## Integrantes

- Luiz Assing ([@LuizAssing](https://github.com/LuizAssing))
- Manoel Camargo
- Lucas Silva ([@Silvalucas777](https://github.com/Silvalucas777))

---

Pokémon e os nomes dos personagens são marcas registradas da Nintendo, Creatures Inc. e GAME FREAK. Projeto acadêmico, sem fins comerciais.
