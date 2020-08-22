Here you can find all new types the library brings

<a name="RxStore"></a>RxStore

```typescript
import { Observable } from 'rxjs';

interface RxStore<T = any> extends Observable<T> {
    dispatch(action: { type: any }): void;
    addReducer(key: string, reducer: any): void;
}
```

<a name="Id"></a>Id

```typescript
export type Id = string | number;
```

<a name="HashFn"></a>HashFn

```typescript
export type HashFn = (ob: any) => string
```

