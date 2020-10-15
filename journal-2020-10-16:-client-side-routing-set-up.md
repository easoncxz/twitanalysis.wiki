Just see this comment:

- https://github.com/easoncxz/twitanalysis/issues/15#issuecomment-709322449

The biggest challenges were:

1. Fiddling with compile errors due to library version mismatches in peer-deps (from `connected-react-router`).
2. Figuring out what `combineReducers` do.

Turns out that `combineReducers` is somewhat handicapped: it merely nests the state/model type, but doesn't nest the action/msg type. As such, the `type:` field in our Msg values are all messed up.

```
% node
Welcome to Node.js v14.9.0.
Type ".help" for more information.
> const R = require('connected-react-router');
undefined
> R.push
[Function (anonymous)]
> R.push('foo')
{
  type: '@@router/CALL_HISTORY_METHOD',
  payload: { method: 'push', args: [ 'foo' ] }
}
> R.push('/foo')
{
  type: '@@router/CALL_HISTORY_METHOD',
  payload: { method: 'push', args: [ '/foo' ] }
}
>
```