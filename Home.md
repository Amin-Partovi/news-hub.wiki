> Folder structure options and naming conventions for software projects

### A typical top-level directory layout

    .
    src/
    ├── components/
    │   ├── elements/
    │   │   ├── button/
    │   │   │   ├── Button.tsx
    │   │   │   └── Button.test.js
    │   │   ├── input
    │   │   ├── select
    │   │   ├── ...
    │   │   └── index.ts
    │   ├── fragments/
    │   │   ├── articleCard/
    │   │   │   ├── ArticleCard.tsx
    │   │   │   └── ArticleCard.test.js
    │   │   ├── datePicker
    │   │   ├── ...
    │   │   └── index.ts
    │   ├── layout/
    │   │   ├── header/
    │   │   │   └── Header.tsx
    │   │   ├── footer
    │   │   ├── container
    │   │   ├── pageLayout
    │   │   ├── ...
    │   │   └── index.ts
    │   └── pages/
    │       ├── home/
    │       │   ├── components/
    │       │   │   ├── Filters.tsx
    │       │   │   └── GuardianNewsList.tsx
    │       │   ├── ...
    │       │   └── Home.tsx
    │       └── index.ts
    ├── utils/
    │   ├── formateDate
    │   ├── request
    │   ├── ...
    │   └── index.ts
    ├── hooks/
    │   ├── useFetchNews.ts
    │   ├── ...
    │   └── index.ts
    ├── queries/
    │   ├── guardian/
    │   │   ├── GuardianQuery.ts
    │   │   ├── types.ts
    │   │   └── ...
    │   ├── newsAPI/
    │   │   └── newsAPIQuery.ts
    │   ├── ...
    │   └── index.ts
    └── types/
        ├── commonQueryTypes.ts
        ├── ...
        └── index.ts

> Use short lowercase names at least for the top-level files and folders except
> `LICENSE`, `README.md`

### Source files