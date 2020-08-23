This is the part, where you start to use the library

- [createPainlessRedux](#createPainlessRedux)
- [createEntity](#createEntity)
- [createWorkspace](#createWorkspace)

### <a name="createPainlessRedux"></a> createPainlessRedux

```typescript
const createPainlessRedux = (
    rxStore: RxStore,
    schema?: Partial<PainlessReduxSchema>,
): PainlessRedux
```

It creates a main instance of painless-redux store. It returns `PainlessRedux`. API reference for PainlessRedux is [here](https://github.com/egorgrushin/painless-redux/wiki/Painless-Redux)

`rxStore: RxStore` - instance of your redux store. It must be reactive. @ngrx/store fits perfectly. Types: [RxStore](https://github.com/egorgrushin/painless-redux/blob/e6ee47601a6da67574f1611f161e3b107bb684ab/src/system-types.ts#L13)

`schema: Partial<PainlessReduxSchema>` - *[optional] [default: respectively to its properties defaults]* the config with next params:

- `name: string`  - *[optional] [default: '@store']* name of key where library state will be stored
- `entityDomainName: string` - *[optional] [default: 'entities']* name of key where entities `Entity` state will be stored
- `workspaceDomainName: string` - *[optional] [default: 'workspaces']* name of key where `Workspace` state will be stored
- `selector: reselect.Selector<any, any>` - *[optional]  [default: (state) => state]* redux selector for library state
- `useAsapSchedulerInLoadingGuards: boolean` - *[optional] [default: true]* whether to use rxjs.asapScheduler in loadingStates guards. Do not concentrate on this option first time you use the library.



### <a name="createEntity"></a> createEntity

```typescript
const createEntity = <T>(
    pr: PainlessRedux,
    schema: Partial<EntitySchema<T>>,
): Entity<T>
```

It creates an entity instance that you will use to manage its state. This will be instance for each of your project entities you want to manage and store in redux. It returns `Entity<T>`. API reference for Workspace is [here](https://github.com/egorgrushin/painless-redux/wiki/Entity)

`pr: PainlessRedux` - the above instance of your painless-redux

`schema: Partial<EntitySchema<T>>` - ***[required]*** the config with next params:

-  `name: string` - ***[required]*** name of your entity. This name will be used in action names and under this name the entity state will be stored.

-  `hashFn: HashFn -` *[optional] [default: combination of [object-hash](https://www.npmjs.com/package/object-hash) and [md5-hash](https://www.npmjs.com/package/md5-hash) libraries]* The hash function that will be used in hashing pages configs to get a key to store the page. Types: [HashFn](https://github.com/egorgrushin/painless-redux/blob/e6ee47601a6da67574f1611f161e3b107bb684ab/src/system-types.ts#L38)
-  `pageSize: number` - *[optional] [default: 300]* the size of page. It will be used in paginaton actions

-  `maxPagesCount: number` - *[optional] [default: Infinity]* the capacity of pages. For control count of cached pages of entities
- `id(data: T): Id ` - *[optional] [default: no default]* the function to know where to get an id of entity when the library tries to store new entity. Types: [Id](https://github.com/egorgrushin/painless-redux/blob/e6ee47601a6da67574f1611f161e3b107bb684ab/src/system-types.ts#L5)

### <a name="createWorkspace"></a> createWorkspace

It creates an workspace that will help you to manage non-array data such a forms, complex states, ui states etc. It returns `Workspace<T>`. API reference for Workspace is [here](https://github.com/egorgrushin/painless-redux/wiki/Workspace)

```typescript
const createWorkspace = <T>(
    pr: PainlessRedux,
    schema: Partial<WorkspaceSchema<T>>,
): Workspace<T>
```

`pr: PainlessRedux` - the above instance of your painless-redux

`schema: Partial<EntitySchema<T>>` - ***[required]*** the config with next params:

- `name: string` - ***[required]*** name of your workspace. This name will be used in action names and under this name the workspace state will be stored.
- `initialValue: T` - *[optional] [default: undefined]* The initial value of your workspace state