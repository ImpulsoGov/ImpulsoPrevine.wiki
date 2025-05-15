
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
 * Exhaustiveness check: O TypeScript pode garantir que todas as variantes possíveis de um tipo sejam implementadas, eliminando o risco de comportamentos indefinidos ou inesperados em tempo de execução.

 ```ts 
"@typescript-eslint/switch-exhaustiveness-check": "error"
 ```
Para desabilitar:
 ```ts 
/* eslint-disable @typescript-eslint/switch-exhaustiveness-check */
 ```
 * Type errors: Sempre use @ts-expect-error com uma descrição clara explicando por que ele é necessário. Evite @ts-ignore, pois ele não rastreia os erros suprimidos.

 ```ts 
'@typescript-eslint/ban-ts-comment': [
'error',
{
  'ts-expect-error': 'allow-with-description'
},
]
 ```
 * 