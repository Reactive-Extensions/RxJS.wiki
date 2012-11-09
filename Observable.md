## <a id="throwException"></a>throwException

Returns an observable sequence that terminates with an exception, using the specified scheduler to send out the single OnError message.

### Syntax ###

```js
Rx.Observable.throwException(exception, [scheduler]);
```

### Parameters ###

* exception
  
  > _Required_ **Any** - Error object used for the sequence's termination.

* scheduler

  > _Optional_ **Scheduler** - Scheduler to send the exceptional termination call. This parameter is typically used when creating a sequence of anonymously typed elements.

### Return Value ###

The observable sequence that terminates exceptionally with the specified exception object.

### Example ###

The follow example shows throwException in action where the observable collection throws an error, and the observer is notified by the onError handler.

```js
var obs = Rx.Observable.throwException(new Error('Error!'));

var subscription = obs.subscribe(
	function () { console.log('next'); },
	function (e) { console.log(error.message); },
	function () { console.log('done');
);

=> Error!
```

### Dependencies ###