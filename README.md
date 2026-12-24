# LabHO: Laboratório de História Oral

Site do Laboratório de História Oral do Departamento de História da UFV. Publica entrevistas com pessoas negras e indígenas da Zona da Mata mineira e com quem construiu a universidade, além da agenda e das produções do laboratório.

![Página inicial](docs/screenshots/01-hero.jpeg)

A primeira versão era um tema de WordPress. Passou para Next.js com Sanity para a equipe do laboratório editar tudo por um painel em português, em `/studio`, sem depender de quem programa.

Feito com Next.js 15, TypeScript, Tailwind, Three.js e Sanity.

## Como rodar

Requer Node 24.

```bash
git clone https://github.com/rafaelcaetite/labho-historia-oral.git
cd labho-historia-oral
npm ci
npm run dev        # http://localhost:3000
npm test
npm run typecheck
npm run build
```

Sem configuração, o site abre com conteúdo de exemplo. Os nomes, falas e fichas em `lib/cms/fixtures.ts` são fictícios.

## Ligar ao Sanity

1. Crie um projeto em [sanity.io/manage](https://sanity.io/manage) e libere `http://localhost:3000` em *API > CORS origins*.
2. Copie `.env.example` para `.env.local` e preencha `NEXT_PUBLIC_SANITY_PROJECT_ID`.
3. Para começar com o conteúdo de exemplo no painel, crie um token *Editor*, preencha `SANITY_API_WRITE_TOKEN` e rode `npm run seed`. Ele só cria o que falta e não sobrescreve edições.
4. Para ver rascunhos no site, preencha `SANITY_API_READ_TOKEN` com um token *Viewer*.

O arquivo `sanity.cli.ts` aponta para o projeto do laboratório. Troque o `projectId` antes de usar a CLI do Sanity.

## Decisões

- As páginas pedem conteúdo a `lib/cms/index.ts` e não sabem de onde ele vem. Isso permite desenvolver e rodar o CI sem credenciais.
- Com o Sanity ligado, entrevista, evento, projeto ou produção que não existe no painel não aparece. Um depoimento fictício no lugar de um real seria grave em um acervo de história oral. Só textos institucionais, como o do rodapé, têm valor padrão.
- As páginas são estáticas e se atualizam a cada 60 segundos. A equipe publica e vê o resultado sem novo deploy.
- Na cena 3D da página inicial, cada personagem é uma entrevista com fala em destaque. A equipe escolhe pele, cabelo e roupa no painel, e `lib/boneco.ts` completa o que ficar em branco.

## Limitações

- Os testes automáticos cobrem só a configuração dos personagens. O CI também confere tipos e build.
- Os vídeos ficam no YouTube e dependem dele.
- O painel do Sanity é pesado (cerca de 1,6 MB de JavaScript no primeiro acesso), mas só carrega em `/studio`.

## Licença

Código sob [GPL 2 ou posterior](LICENSE). Marcas da UFV, a pintura da página inicial e o conteúdo do acervo pertencem aos seus autores e não estão cobertos por ela.
