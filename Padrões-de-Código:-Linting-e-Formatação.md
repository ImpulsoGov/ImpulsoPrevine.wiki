
# Padrões de Código: Linting e Formatação

Essa página visa documentar e permitir a adoção de práticas consistentes de linting e formatação de código, alinhadas ao [Guia de estilo de typescript](https://mkosir.github.io/typescript-style-guide/), para garantir qualidade, legibilidade e manutenibilidade do código.

### Ferramentas utilizadas:
* [ESLint](https://typescript-eslint.io/): Para análise estática de código, identificando problemas e impondo regras de estilo.
* [Prettier](https://prettier.io/): Para formatação automática e consistente.

### Recomendações de boas práticas:
Conforme o guia de estilo, adote as seguintes práticas:
 * Utilize const sempre que possível para garantir imutabilidade.
 * Prefira type em vez de interface para definições de tipos.
 * Evite o uso de any; opte por tipos explícitos.
 * Utilize Readonly e ReadonlyArray para estruturas imutáveis.
 * Prefira funções puras e sem efeitos colaterais.
 * Mantenha convenções de nomenclatura consistentes e descritivas.
 * Faça com que a maioria das propriedades de objetos sejam obrigatórias (use propriedades opcionais com moderação).
 * Adote discriminated unions para representar variações de tipos de forma segura.
 * Evite type assertions e prefira definições de tipos corretas desde o início.
 * Prefira named exports (exportações nomeadas).

***

### Regras de Linting:

* **Exhaustiveness check**: O TypeScript pode garantir que todas as variantes possíveis de um tipo sejam implementadas, eliminando o risco de comportamentos indefinidos ou inesperados em tempo de execução.

  ```ts
  "@typescript-eslint/switch-exhaustiveness-check": "error"
  ```

  Para desabilitar:

  ```ts
  /* eslint-disable @typescript-eslint/switch-exhaustiveness-check */
  ```

* **Comentários de TypeScript**: Sempre use `@ts-expect-error` com uma descrição clara explicando por que ele é necessário. Evite `@ts-ignore`, pois ele não rastreia os erros suprimidos.

  ```ts
  '@typescript-eslint/ban-ts-comment': [
    'error',
    {
      'ts-expect-error': 'allow-with-description'
    },
  ]
  ```

  Para desabilitar:

  ```ts
  /* eslint-disable @typescript-eslint/ban-ts-comment */
  ```

* **Consistência na definição de tipos**: Força o uso de `type` ao invés de `interface`.

  ```ts
  "@typescript-eslint/consistent-type-definitions": ["error", "type"]
  ```

  Para desabilitar:

  ```ts
  /* eslint-disable @typescript-eslint/consistent-type-definitions */
  ```

* **Tipos de array consistentes**: Prefere o uso de `Array<T>` ao invés de `T[]`.

  ```ts
  "@typescript-eslint/array-type": ["error", { default: "generic" }]
  ```

  Para desabilitar:

  ```ts
  /* eslint-disable @typescript-eslint/array-type */
  ```

* **Importação de tipos separada**: Garante que tipos sejam importados usando `import type` para melhorar performance e clareza.

  ```ts
  "@typescript-eslint/consistent-type-imports": "error"
  ```

  Para desabilitar:

  ```ts
  /* eslint-disable @typescript-eslint/consistent-type-imports */
  ```

* **Tipo de retorno explícito em funções**: Exige que você defina o tipo de retorno em funções. [Warn]

  ```ts
  "@typescript-eslint/explicit-function-return-type": "warn"
  ```

  Para desabilitar:

  ```ts
  /* eslint-disable @typescript-eslint/explicit-function-return-type */
  ```

* **Proibição de enums**: Enums são proibidos. Use `const assertions` ou `union types` em vez disso.

  ```ts
  "no-restricted-syntax": [
    "error",
    {
      selector: "TSEnumDeclaration",
      message: "Replace enum with a literal type or a const assertion."
    }
  ]
  ```

  Para desabilitar:

  ```ts
  /* eslint-disable no-restricted-syntax */
  ```

* **Convenções de nomenclatura**: Define padrões para nomes de variáveis, tipos e parâmetros de tipo genéricos. [Warn]

  ```ts
  "@typescript-eslint/naming-convention": [
    "warn",
    {
      selector: "variable",
      types: ["boolean"],
      format: ["PascalCase"],
      prefix: ["is", "are", "should", "has", "can", "did", "will"]
    },
    {
      selector: "typeAlias",
      format: ["PascalCase"]
    },
    {
      selector: "typeParameter",
      format: ["PascalCase"],
      custom: { regex: "^T[A-Z]", match: true }
    }
  ]
  ```

  Para desabilitar:

  ```ts
  /* eslint-disable @typescript-eslint/naming-convention */
  ```

* **Nomes de handlers em componentes React**: Define que handlers comecem com `handle` e as props com `on`.

  ```ts
  "react/jsx-handler-names": [
    "error",
    {
      eventHandlerPrefix: "handle",
      eventHandlerPropPrefix: "on"
    }
  ]
  ```

  Para desabilitar:

  ```ts
  /* eslint-disable react/jsx-handler-names */
  ```

* **Regras de Hooks do React**: Garante que hooks sejam nomeados em Camel case, com o prefixo 'use'.

  ```ts
  "react-hooks/rules-of-hooks": "error"
  ```

  Para desabilitar:

  ```ts
  /* eslint-disable react-hooks/rules-of-hooks */
  ```

* **Uso correto de useState**: Força o uso de `useState` com uma convenção simétrica, exemplo: `[isActive, setIsActive] = useState()`.

  ```ts
  "react/hook-use-state": "error"
  ```

  Para desabilitar:

  ```ts
  /* eslint-disable react/hook-use-state */
  ```
