```typescript
export type PainlessRedux = {
    name: string;
    schema: PainlessReduxSchema;
    registerSlot<TState, TActionTypes, TActions extends AnyAction>(
        type: SlotTypes,
        name: string,
        reducer: Reducer<TState, TActions>,
        actionCreators: SameShaped<TActionTypes, ActionCreator<TActionTypes, TActions>>,
    ): {
        selector: Selector<PainlessReduxState, TState>;
        dispatcher: Dispatcher<TActionTypes, TActions>;
        selectManager: SelectManager;
    };
    getReducer(): Reducer<PainlessReduxState, PayloadAction>;
}
```

This is main instance of the library. It is used for register new slots ([Entities](https://github.com/egorgrushin/painless-redux/wiki/Main-Factories#-createentity) or [Workspaces](https://github.com/egorgrushin/painless-redux/wiki/Main-Factories#-createworkspace)). Also, it the main point of connection to your project. It has next members:

`name: string` - name of key where the library state stored in redux.

`schema: PainlessReduxSchema` - schema that was passed using [createPainlessRedux](https://github.com/egorgrushin/painless-redux/wiki/Main-Factories#createPainlessRedux) factory

`registerSlot` - method that add either Entity or Workspace. This method is used by [Entities](https://github.com/egorgrushin/painless-redux/wiki/Main-Factories#-createentity) or [Workspaces](https://github.com/egorgrushin/painless-redux/wiki/Main-Factories#-createworkspace) factories. You don't have to call it explicit.

`getReducer` - this method allows you to get the full library's reducer. In 99.99% cases you don't have to use it.