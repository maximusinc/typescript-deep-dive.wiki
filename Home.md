Welcome to the typescript-deep-dive wiki!

### keyof usage

``` typescript
interface Some { 
    id: number;
    name: string;
}
 // SomeValuesType will be `number | string`
type SomeValuesType = Some[keyof Some];
// SomeKeys will be `id | name` 
type SomeKeys = keyof User;
```