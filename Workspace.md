[Type reference](https://github.com/egorgrushin/painless-redux/blob/8d4f24bdcaa2918cbfcfa5104aa57d6a313788cf/src/workspace/types.ts#L12)

This is a class that you will use to manipulate and store non-array data such a forms, complex states, ui states etc.

`actionCreators: WorkspaceActionCreators<T>` - this is all redux action creators that workspace uses. It will help you in cases when you need to perform actions manually and explicit. In 99.99% cases you won't need it.

* Get methods
  * [get$](#get_observable)
  * [getLoadingState$](#getLoadingState_observable)
* Dispatch methods
  * [change](#change)
  * [setLoadingState](#setLoadingState)
  * [batch](#batch)
* Mixed methods (Get + Dispatch methods combinations)
  * [changeRemote$](#changeRemote_observable)

### Get methods:

<a name="get_observable"></a>

```typescript
get$(): Observable<T | undefined>
```

It returns observable that will listen to the actual workspace value.

<a name="getLoadingState_observable"></a>

```typescript
getLoadingState$(isAsap? boolean): Observable<LoadingState | undefined>
```

It returns observable that will listen to the full workspace loading state. LoadingState for workspace is changed for every action that runs remote action.  `isAsap` flag will set scheduler for this observable to [asapScheduler](https://rxjs.dev/api/index/const/asapScheduler).



### Dispatch methods:

<a name="change"></a>

```typescript
change: (
    patch: PatchRequest<T>,
    label: string,
    options?: ChangeOptions,
) => WorkspaceActions
```

This method will dispatch an action that will change workspace value using `patch`.

`patch: PatchRequest<T>` - ***[required]*** a patch to apply. It can be either deep partial object of `T`, or a function that will accept previous value from store and return a deep partial object of `T.`

`options: ChangeOptions` - *[optional]*:

* `merge: boolean` - *[optional] [default: true]* whether to merge patch with exist workspace value or to replace it with patch.  Merge is perfromed by [merge](https://github.com/egorgrushin/painless-redux/blob/2a06bb1d951db1912f3fb5846eb4ce5588cac8e6/src/utils.ts#L41) util.

<a name="setLoadingState"></a>

```typescript
setLoadingState(
    state: LoadingState,
    key?: string,
    options?: LoadingStateSetOptions,
): WorkspaceActions;
```

This will dispatch an action and store new loading `state`.

`state: LoadingState` - ***[required]*** loading state to store

`key: string` - *[optional]* a key to set loading state as child loading state

`options: LoadingStateSetOptions` - *[optional]* - no options is now available

<a name="batch"></a>

```typescript
batch(
    actions: WorkspaceActions[],
): WorkspaceActions;
```

This method allows you to dispatch several actions manually and explicit. 

### Mixed methods:

<a name="changeRemote_observable"></a>

```typescript
    changeRemote$(
        patch: PatchRequest<T>,
        dataSource$: Observable<DeepPartial<T> | undefined>,
        label: string,
        options?: ChangeOptions,
    ): Observable<DeepPartial<T>>;
```

This method will subscribe to `dataSource$` and apply patch using [change](#change) method. It will also affect loading state using [setLoadingState](#setLoadingState). This method returns **cold** observable.

`patch: PatchRequest<T>` - ***[required]*** the patch to apply. It can be either deep partial object of `T`, or a function that will accept previous value from store and return a deep partial object of `T.` 

This patch will be used if `options.optimistic` equals `true`. In basic cases you have to pass `undefined` and the patch will be recieved from `dataSource$`

`dataSource$: Observable<T>` - ***[required]*** the source of patch.

`label: string` - ***[required]*** the label to assotiate the action in Redux Dev Tools.

`options: ChangeOptions` - *[optional]*:

* `merge: boolean` - *[optional] [default: true]* whether to merge patch with exist entity or to replace it with patch.  whether to merge entity isntances if there is instances with the same id. Merge is perfromed by [merge](https://github.com/egorgrushin/painless-redux/blob/2a06bb1d951db1912f3fb5846eb4ce5588cac8e6/src/utils.ts#L41) util.
* `ifNotExist: boolean` -  *[optional] [default: false]* to create an entity if no entity with given `id` exists
* `optimistic: boolean` - *[optional] [default: false]* whether to use optimistic strategy. More detailed [here](https://github.com/egorgrushin/painless-redux/wiki/Optimistic)
