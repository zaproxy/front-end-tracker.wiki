## Definition, usage

Hooks gather the code that allows to bind a "behavior in the front-end" (DOM event, Storage interaction, DOM mutations, Network access, etc.) to a function that will feed the `mailbox`.

You can see how they are used in [front-end-tracker/src/index.js](https://github.com/zaproxy/front-end-tracker/blob/master/src/index.js).
You can learn more about how to use them in the [API documentation](https://github.com/zaproxy/front-end-tracker/wiki#api-documentation) (has to be generated locally).
  * Each hook is instantiated and then receive its options.
  * In these options is declared the `callback` function, that will be called every time such a "behavior in the front-end" will happen.
  * In our case, this callback function pushes a "report" to the mailbox.

Their implementation depend on which "behavior in the front-end" they correspond to.

The basic idea is as follows, for example if we want to create a hook around a `sample-front-function` (exposed by an API available in the browser):
  * keep a reference to the `sample-front-function` function
  * replace it's implementation by a function which:
     - report the necessary content: `do-some-reporting()`
     - then call the saved function, thus triggering the expected behavior

```javascript
real-sample-front-fn = sample-front-fn;

sample-front-fn = function (arguments) {
  do-some-reporting();
  real-sample-front-fn(arguments);
}
```


## List

So far, the following hooks have been implemented:
  * `EventListenerHook`, to bind to different DOM events that can be triggered
  * `StorageHook`, to bind to any Storage interaction that can happen


## Create and update

Hooks are defined in the following folder: [front-end-tracker/src/hooks](https://github.com/zaproxy/front-end-tracker/tree/master/src/hooks) .

`StorageHook` has been written for this project. It does not have any particular options.

However, `EventListenerHook` have been copy-pasted from [github.com/webcompat/tinker-tester-developer-spy/content.js](https://github.com/webcompat/tinker-tester-developer-spy/blob/master/content.js) .

Which makes its update... tricky: as the code from [webcompat/tinker-tester-developer-spy](https://github.com/webcompat/tinker-tester-developer-spy/) can be updated, changes need to be manually ported here.

#### What to do?

Here is some help and tips if one need to update the hooks from [webcompat/tinker-tester-developer-spy](https://github.com/webcompat/tinker-tester-developer-spy/):
  * copy the `const EventListenerHook = (function() {...});` (can span hundreds of lines)
    - only what's inside the `...` will end up in our file
    - the hook will be exposed by a `module.exports`
  * it's a firefox plugin, so some code is useless to us
    - enabling, disabling
    - communication
  * some features are unwanted
    - DOM selectors
    - report when events are added and removed: `onEventAdded`, `onEventRemoved`
    - logic in what it hooks to (can log a trace, start a debugger, etc. in the case of the plugin, we just want to call `opts.callback`)