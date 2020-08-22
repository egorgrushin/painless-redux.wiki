[Type reference](https://github.com/egorgrushin/painless-redux/blob/e6ee47601a6da67574f1611f161e3b107bb684ab/src/entity/types.ts#L177)

This is the main class that you will use to manipulate and store entity's instances. It has next members:

`actionCreators: EntityActionCreators<T>` - this is all redux action creators that entity uses. It will help you in cases when you need to perform actions manually and explicit. In 99.99% cases you won't need it.

* Get methods
  * [get$](#get_observable)
  * [getDictionary$](#getDictionary_observable)
  * [getById$](#getById_observable)
  * [getLoadingState$](#getLoadingState_observable)
  * [getLoadingStateById$](#getLoadingStateById_observable)
  * [getLoadingStateByIds$](#getLoadingStateByIds_observable)
  * [getPage$](#getPage_observable)
  * [getPageLoadingState$](#getPageLoadingState_observable)
  * [getAll$](#getAll_observable)
  * [getPages$](#getPages_observable)
* Dispatch methods
  * [add](#add)
  * [addWithId](#addWithId)
  * [resolveAdd](#resolveAdd)
  * [addList](#addList)
  * [change](#change)
  * [changeList](#changeList)
  * [changeListWithId](#changeListWithId)
  * [changeWithId](#changeWithId)
  * [resolveChange](#resolveChange)
  * [resolveChangeList](#resolveChangeList)
  * [resolveRemove](#resolveRemove)
  * [restoreRemoved](#restoreRemoved)
  * [remove](#remove)
  * [setLoadingState](#setLoadingState)
  * [clear](#clear)
  * [clearAll](#clearAll)
  * [setLoadingStateById](#setLoadingStateById)
  * [setLoadingStateByIds](#setLoadingStateByIds)
  * [setLoadingStateForKey](#setLoadingStateForKey)
  * [setLoadingStateBus](#setLoadingStateBus)
  * [batch](#batch)
  * [affectLoadingState](#affectLoadingState)
  * [affectLoadingStateById](#affectLoadingStateById)
  * [affectLoadingStateByConfigOrId](#affectLoadingStateByConfigOrId)
* Mixed methods (Get + Dispatch methods combinations)
  * [loadById$](#loadById_observable)
  * [get$](#get_observable)
  * [getDictionary$](#getDictionary_observable)
  * [getById$](#getById_observable)
  * [addRemote$](#addRemote_observable)
  * [changeRemote$](#changeRemote_observable)
  * [changeListRemote$](#changeListRemote_observable)
  * [removeRemote$](#removeRemote_observable)

Get methods:

<a name="get_observable"></a>

```typescript
get$(config: unknown): Observable<T[] | undefined>
```

<a name="`getDictionary_observable"></a>

```typescript
getDictionary$(config: unknown): Observable<Dictionary<T>>
```

<a name="getById_observable"></a>

```typescript
getById$(id: Id): Observable<T | undefined>
```

<a name="`getLoadingState_observable"></a>

```typescript
getLoadingState$(): Observable<LoadingState | undefined>
```

<a name="getLoadingStateById_observable"></a>

```typescript
getLoadingStateById$(
    id: Id,
    isAsap?: boolean,
): Observable<LoadingState | undefined>;
```

<a name="getLoadingStateByIds_observable"></a>

```typescript
getLoadingStateByIds$(
    ids: Id[],
    isAsap?: boolean,
): Observable<LoadingState | undefined>;
```

<a name="getPage_observable"></a>

```typescript
getPage$(
    config: unknown,
    isAsap?: boolean,
): Observable<Page | undefined>;
```

<a name="getPageLoadingState_observable"></a>

```typescript
getPageLoadingState$(
    config: unknown,
    isAsap?: boolean,
): Observable<LoadingState | undefined>;
```

<a name="getAll_observable"></a>

```typescript
getAll$(): Observable<T[] | undefined>;
```

<a name="getPages_observable"></a>

```typescript
getPages$(): Observable<Page[]>;
```

Dispatch methods:

<a name="add"></a>

```typescript
add(
    data: T,
    config?: unknown,
    options?: EntityAddOptions,
): EntityActions;
```

<a name="addWithId"></a>

```typescript
addWithId(
    data: T,
    tempId: string,
    config?: unknown,
    options?: EntityAddOptions,
): EntityActions;
```

<a name="resolveAdd"></a>

```typescript
resolveAdd(
    data: T | undefined,
    success: boolean,
    tempId: string,
    config?: unknown,
    options?: EntityAddOptions,
): EntityActions;
```

<a name="addList"></a>

```typescript
addList(
    data: T[],
    config?: unknown,
    isReplace?: boolean,
    hasMore?: boolean,
    options?: EntityAddListOptions,
): EntityActions;
```

<a name="change"></a>

```typescript
change(
    id: Id,
    patch: PatchRequest<T>,
    options?: ChangeOptions,
): EntityActions;
```

<a name="changeList"></a>

```typescript
changeList(
    patches: IdPatchRequest<T>[],
    options?: ChangeOptions,
): EntityActions;
```

<a name="changeListWithId"></a>

```typescript
changeListWithId(
    patches: IdPatchRequest<T>[],
    changeId: string,
    options?: ChangeOptions,
): EntityActions;
```

<a name="changeWithId"></a>

```typescript
changeWithId(
    id: Id,
    patch: PatchRequest<T>,
    changeId: string,
    options?: ChangeOptions,
): EntityActions;
```

<a name="resolveChange"></a>

```typescript
resolveChange(
    id: Id,
    changeId: string,
    success: boolean,
    remotePatch?: DeepPartial<T>,
    options?: ChangeOptions,
): EntityActions;
```

<a name="resolveChangeList"></a>

```typescript
resolveChangeList(
    patches: IdPatch<T>[],
    changeId: string,
    success: boolean,
    options?: ChangeOptions,
): EntityActions;
```

<a name="resolveRemove"></a>

```typescript
resolveRemove(
    id: Id,
    success: boolean,
    options?: EntityRemoveOptions,
): EntityActions;
```

<a name="restoreRemoved"></a>

```typescript
restoreRemoved(
    id: Id,
): EntityActions;
```

<a name="remove"></a>

```typescript
remove(
    id: Id,
    options?: EntityRemoveOptions,
): EntityActions;
```

<a name="setLoadingState"></a>

```typescript
setLoadingState(
    state: LoadingState,
    config?: unknown,
    options?: EntitySetLoadingStateOptions,
): EntityActions;
```

<a name="clear"></a>

```typescript
clear(config: unknown): EntityActions;
```

<a name="clearAll"></a>

```typescript
clearAll(): EntityActions;
```

<a name="setLoadingStateById"></a>

```typescript
setLoadingStateById(
    id: Id,
    state: LoadingState,
    options?: EntitySetLoadingStateOptions,
): EntityActions;
```

<a name="setLoadingStateByIds"></a>

```typescript
setLoadingStateByIds(
    ids: Id[],
    state: LoadingState,
    options?: EntitySetLoadingStateOptions,
): EntityActions;
```

<a name="setLoadingStateForKey"></a>

```typescript
setLoadingStateForKey(
    id: Id,
    key: string,
    state: LoadingState,
    options?: EntitySetLoadingStateOptions,
): EntityActions;
```

<a name="setLoadingStateBus"></a>

```typescript
setLoadingStateBus(
    state: LoadingState,
    id?: Id,
    config?: unknown,
    key?: string,
): EntityActions;
```

<a name="batch"></a>

```typescript
batch(
    actions: EntityActions[],
): EntityActions;
```

<a name="affectLoadingState"></a>

```typescript
affectLoadingState(
    config?: unknown,
    key?: string,
    rethrow?: boolean,
): AffectLoadingStateFactory;
```

<a name="affectLoadingStateById"></a>

```typescript
affectLoadingStateById(
    id?: Id,
    key?: string,
    rethrow?: boolean,
): AffectLoadingStateFactory;
```

<a name="affectLoadingStateByConfigOrId"></a>

```typescript
affectLoadingStateByConfigOrId(
    config?: unknown,
    id?: Id,
    key?: string,
    rethrow?: boolean,
): AffectLoadingStateFactory;
```

Mixed methods (Get + Dispatch methods combinations):

<a name="config"></a>

```typescript
 loadList$(
        config: unknown,
        dataSource: Observable<ResponseArray<T>> | Response$Factory<T>,
        options?: EntityLoadListOptions,
        paginatorSubj?: BehaviorSubject<boolean>,
    ): Observable<PaginatedResponse<T>>;
```

<a name="loadById_observable"></a>

```typescript
    loadById$(
        id: Id,
        dataSource$: Observable<T>,
        options?: EntityLoadOptions,
    ): Observable<T>;
```

<a name="get_observable"></a>

```typescript
    get$(
        config: unknown,
        dataSource?: Observable<ResponseArray<T>> | Response$Factory<T>,
        options?: EntityGetListOptions,
        paginatorSubj?: BehaviorSubject<boolean>,
    ): Observable<T[] | undefined>;
```

<a name="getDictionary_observable"></a>

```typescript
    getDictionary$(
        config: unknown,
        dataSource?: Observable<ResponseArray<T>> | Response$Factory<T>,
        options?: EntityGetListOptions,
        paginatorSubj?: BehaviorSubject<boolean>,
    ): Observable<Dictionary<T>>;
```

<a name="getById_observable"></a>

```typescript
    getById$(
        id: Id,
        dataSource?: Observable<T>,
        options?: EntityGetOptions,
    ): Observable<T | undefined>;
```

<a name="addRemote_observable"></a>

```typescript
    addRemote$(
        entity: T,
        config: unknown,
        dataSource$: Observable<T>,
        options?: EntityAddOptions,
    ): Observable<T>;
```

<a name="changeRemote_observable"></a>

```typescript
    changeRemote$(
        id: Id,
        patch: PatchRequest<T>,
        dataSource$: Observable<DeepPartial<T> | undefined>,
        options?: ChangeOptions,
    ): Observable<DeepPartial<T> | undefined>;
```

<a name="changeListRemote_observable"></a>

```typescript
    changeListRemote$(
        patches: IdPatchRequest<T>[],
        dataSource$: Observable<IdPatch<T>[] | undefined>,
        options?: ChangeOptions,
    ): Observable<IdPatch<T>[] | undefined>;
```

<a name="removeRemote_observable"></a>

```typescript
    removeRemote$<R>(
        id: Id,
        observable: Observable<R>,
        options?: EntityRemoveOptions,
    ): Observable<R>;
```

```typescript
    removeRemote$<R>(
        id: Id,
        observable: Observable<R>,
        options?: EntityRemoveOptions,
    ): Observable<R>;
```