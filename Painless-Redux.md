[Type reference](https://github.com/egorgrushin/painless-redux/blob/e6ee47601a6da67574f1611f161e3b107bb684ab/src/painless-redux/types.ts#L31)

This is main instance of the library. It is used for register new slots ([Entities](https://github.com/egorgrushin/painless-redux/wiki/Main-Factories#-createentity) or [Workspaces](https://github.com/egorgrushin/painless-redux/wiki/Main-Factories#-createworkspace)). Also, it the main point of connection to your project. It has next members:

`name: string` - name of key where the library state stored in redux.

`schema: PainlessReduxSchema` - schema that was passed using [createPainlessRedux](https://github.com/egorgrushin/painless-redux/wiki/Main-Factories#createPainlessRedux) factory

`registerSlot` - method that add either Entity or Workspace. This method is used by [Entities](https://github.com/egorgrushin/painless-redux/wiki/Main-Factories#-createentity) or [Workspaces](https://github.com/egorgrushin/painless-redux/wiki/Main-Factories#-createworkspace) factories. You don't have to call it explicit.

`getReducer` - this method allows you to get the full library's reducer. In 99.99% cases you don't have to use it.

